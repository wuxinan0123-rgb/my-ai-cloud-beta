import os, json, sqlite3, uuid, math, hashlib, hmac, secrets, time
from urllib.parse import urlsplit
from contextvars import ContextVar
from contextlib import contextmanager
from pathlib import Path
from datetime import datetime, timezone
from urllib.request import Request, urlopen
from urllib.error import HTTPError, URLError
from fastapi import FastAPI, HTTPException, Request, Response
from fastapi.responses import FileResponse
from fastapi.staticfiles import StaticFiles
from pydantic import BaseModel, Field

BASE = Path(__file__).resolve().parent
DATA_DIR = Path(os.getenv("MYAI_DATA_DIR", str(BASE / "data"))).resolve()
DATA_DIR.mkdir(parents=True, exist_ok=True)
AUTH_DB = DATA_DIR / "accounts.db"
DB = Path(os.getenv("MYAI_DB_PATH", str(DATA_DIR / "legacy.sqlite3")))
TENANT_DB = ContextVar("myai_tenant_db", default=None)
SESSION_COOKIE = "myai_session"
SESSION_DAYS = int(os.getenv("MYAI_SESSION_DAYS", "30"))
COOKIE_SECURE = os.getenv("MYAI_COOKIE_SECURE", "false").lower() == "true"
INVITE_CODE = os.getenv("MYAI_INVITE_CODE", "")
ALLOW_OPEN_SIGNUP = os.getenv("MYAI_ALLOW_OPEN_SIGNUP", "false").lower() == "true"

KEY = os.getenv("MODEL_API_KEY", "")
URL = os.getenv("MODEL_BASE_URL", "https://api.openai.com/v1").rstrip("/")
MODEL = os.getenv("MODEL_NAME", "gpt-4.1-mini")
EMBED_MODEL = os.getenv("EMBEDDING_MODEL", "text-embedding-3-small")
app = FastAPI(title="MY AI", version="0.5.1", docs_url=None, redoc_url=None, openapi_url=None)
app.mount("/static", StaticFiles(directory=BASE / "static"), name="static")

def ts(): return datetime.now(timezone.utc).isoformat()
@contextmanager
def conn():
    active_db = TENANT_DB.get() or DB
    Path(active_db).parent.mkdir(parents=True, exist_ok=True)
    c = sqlite3.connect(active_db, timeout=20)
    c.row_factory = sqlite3.Row
    c.execute("PRAGMA foreign_keys=ON")
    c.execute("PRAGMA busy_timeout=20000")
    try:
        yield c
        c.commit()
    except Exception:
        c.rollback()
        raise
    finally:
        c.close()
def query(sql, args=()):
    with conn() as c: return [dict(x) for x in c.execute(sql, args).fetchall()]
def run(sql, args=()):
    with conn() as c: c.execute(sql, args); c.commit()
@contextmanager
def auth_conn():
    c=sqlite3.connect(AUTH_DB, timeout=20); c.row_factory=sqlite3.Row
    c.execute("PRAGMA journal_mode=WAL")
    c.execute("PRAGMA busy_timeout=20000")
    try:
        yield c
        c.commit()
    except Exception:
        c.rollback()
        raise
    finally:
        c.close()

def init_auth():
    with auth_conn() as c:
        c.executescript("""
        CREATE TABLE IF NOT EXISTS users(
          id TEXT PRIMARY KEY, email TEXT UNIQUE NOT NULL, password_hash TEXT NOT NULL,
          created_at TEXT NOT NULL, status TEXT NOT NULL DEFAULT 'active');
        CREATE TABLE IF NOT EXISTS sessions(
          token_hash TEXT PRIMARY KEY, user_id TEXT NOT NULL, expires_at REAL NOT NULL,
          created_at TEXT NOT NULL, FOREIGN KEY(user_id) REFERENCES users(id) ON DELETE CASCADE);
        CREATE INDEX IF NOT EXISTS idx_sessions_user ON sessions(user_id);
        """)

def password_hash(password, salt=None):
    salt=salt or secrets.token_bytes(16)
    digest=hashlib.pbkdf2_hmac("sha256",password.encode(),salt,310000)
    return salt.hex()+"$"+digest.hex()

def password_valid(password, stored):
    try:
        salt_hex,digest_hex=stored.split("$",1)
        actual=hashlib.pbkdf2_hmac("sha256",password.encode(),bytes.fromhex(salt_hex),310000).hex()
        return hmac.compare_digest(actual,digest_hex)
    except Exception: return False

def token_digest(token): return hashlib.sha256(token.encode()).hexdigest()

def session_user(token):
    if not token: return None
    with auth_conn() as c:
        row=c.execute("SELECT users.id,users.email,users.status,sessions.expires_at FROM sessions JOIN users ON users.id=sessions.user_id WHERE sessions.token_hash=?",(token_digest(token),)).fetchone()
        if not row or row["status"]!="active" or row["expires_at"]<time.time(): return None
        return {"id":row["id"],"email":row["email"]}

init_auth()
AUTH_ATTEMPTS = {}

def auth_rate_limit(key, limit=8, window=900):
    now=time.time()
    # Bound memory use under scans with many distinct source keys.
    if len(AUTH_ATTEMPTS) > 10000:
        for old_key, stamps in list(AUTH_ATTEMPTS.items()):
            kept = [t for t in stamps if now - t < window]
            if kept: AUTH_ATTEMPTS[old_key] = kept
            else: AUTH_ATTEMPTS.pop(old_key, None)
    recent=[t for t in AUTH_ATTEMPTS.get(key,[]) if now-t<window]
    if len(recent)>=limit: raise HTTPException(429,"操作过于频繁，请 15 分钟后再试")
    recent.append(now); AUTH_ATTEMPTS[key]=recent

def init():
    with conn() as c:
        c.execute("PRAGMA journal_mode=WAL")
        c.executescript("""
        CREATE TABLE IF NOT EXISTS memories(id TEXT PRIMARY KEY,content TEXT,category TEXT,source TEXT,created_at TEXT);
        CREATE TABLE IF NOT EXISTS messages(id TEXT PRIMARY KEY,role TEXT,content TEXT,created_at TEXT);
        CREATE TABLE IF NOT EXISTS tasks(id TEXT PRIMARY KEY,title TEXT,priority TEXT,status TEXT,created_at TEXT);
        CREATE TABLE IF NOT EXISTS projects(id TEXT PRIMARY KEY,title TEXT,description TEXT,status TEXT,created_at TEXT,updated_at TEXT);
        CREATE TABLE IF NOT EXISTS profile(id INTEGER PRIMARY KEY CHECK(id=1),principles TEXT,workstyle TEXT,collaboration TEXT,updated_at TEXT);
        CREATE TABLE IF NOT EXISTS feedback(id TEXT PRIMARY KEY,helpful TEXT,correction TEXT,next_time TEXT,created_at TEXT);
        INSERT OR IGNORE INTO profile(id,principles,workstyle,collaboration,updated_at) VALUES(1,'','','','');
        CREATE TABLE IF NOT EXISTS memory_proposals(
          id TEXT PRIMARY KEY, content TEXT NOT NULL, category TEXT NOT NULL, source TEXT,
          confidence REAL NOT NULL DEFAULT 0.5, source_message_ids TEXT, conflict_flag INTEGER DEFAULT 0,
          conflict_note TEXT DEFAULT '', status TEXT NOT NULL DEFAULT 'pending', created_at TEXT, reviewed_at TEXT);
        CREATE TABLE IF NOT EXISTS profile_versions(
          id TEXT PRIMARY KEY, principles TEXT, workstyle TEXT, collaboration TEXT,
          source TEXT, created_at TEXT);
        CREATE TABLE IF NOT EXISTS growth_proposals(
          id TEXT PRIMARY KEY, field TEXT NOT NULL, proposed_value TEXT NOT NULL,
          rationale TEXT, source_feedback_id TEXT, status TEXT NOT NULL DEFAULT 'pending',
          created_at TEXT, reviewed_at TEXT);
        CREATE TABLE IF NOT EXISTS action_permissions(
          action_type TEXT PRIMARY KEY, level TEXT NOT NULL, enabled INTEGER NOT NULL DEFAULT 0,
          updated_at TEXT);
        CREATE TABLE IF NOT EXISTS action_audit(
          id TEXT PRIMARY KEY, action_type TEXT NOT NULL, description TEXT NOT NULL,
          permission_level TEXT NOT NULL, status TEXT NOT NULL, detail TEXT,
          created_at TEXT);
        CREATE TABLE IF NOT EXISTS memory_embeddings(
          memory_id TEXT PRIMARY KEY REFERENCES memories(id) ON DELETE CASCADE,
          embedding_json TEXT NOT NULL, model TEXT, updated_at TEXT);
        """)
        # Safe defaults: every action category starts disabled.
        for typ, level in [("read_local_data","low"),("create_task","medium"),
                           ("send_message","high"),("purchase","critical"),
                           ("external_account_change","critical")]:
            c.execute("INSERT OR IGNORE INTO action_permissions VALUES(?,?,0,?)",(typ,level,ts()))
        c.commit()
init()

class Memory(BaseModel):
    content: str = Field(min_length=1, max_length=10000)
    category: str = "想法"
    source: str = "用户主动保存"
class Task(BaseModel):
    title: str = Field(min_length=1, max_length=500)
    priority: str = "普通"
class Profile(BaseModel):
    principles: str = ""
    workstyle: str = ""
    collaboration: str = ""
class Feedback(BaseModel):
    helpful: str = ""
    correction: str = ""
    next_time: str = ""
class Chat(BaseModel):
    message: str = Field(min_length=1, max_length=12000)
class ProposalDecision(BaseModel):
    decision: str
class ActionPermission(BaseModel):
    enabled: bool
class AuditAction(BaseModel):
    action_type: str
    description: str = Field(min_length=1, max_length=2000)
    detail: str = ""
    user_approved: bool = False

class RegisterRequest(BaseModel):
    email: str = Field(min_length=5, max_length=254)
    password: str = Field(min_length=12, max_length=128)
    invite_code: str = ""
class LoginRequest(BaseModel):
    email: str = Field(min_length=5, max_length=254)
    password: str = Field(min_length=1, max_length=128)

@app.middleware("http")
async def security_and_tenant(request: Request, call_next):
    path=request.url.path
    public=(path=="/" or path.startswith("/static/") or path=="/api/health" or path.startswith("/api/auth/") or path=="/favicon.ico")
    response=None
    if request.method in ("POST","PUT","PATCH","DELETE"):
        origin=request.headers.get("origin")
        if origin:
            origin_host=urlsplit(origin).netloc.lower()
            expected_host=request.headers.get("host","").lower()
            if origin_host != expected_host:
                response=Response("Origin not allowed",status_code=403)
    user=None
    if response is None and not public:
        user=session_user(request.cookies.get(SESSION_COOKIE))
        if not user:
            if path.startswith("/api/"):
                response=Response('{"detail":"请先登录"}',status_code=401,media_type="application/json")
            else:
                response=Response("请先登录 MY AI。",status_code=401,media_type="text/plain; charset=utf-8")
    if response is None:
        token=TENANT_DB.set(DATA_DIR / "users" / (user["id"]+".sqlite3") if user else None)
        try:
            response=await call_next(request)
        finally:
            TENANT_DB.reset(token)
    response.headers["X-Content-Type-Options"]="nosniff"
    response.headers["Referrer-Policy"]="strict-origin-when-cross-origin"
    response.headers["X-Frame-Options"]="DENY"
    response.headers["Permissions-Policy"]="camera=(), microphone=(), geolocation=()"
    response.headers["Cross-Origin-Resource-Policy"]="same-origin"
    response.headers["X-Permitted-Cross-Domain-Policies"]="none"
    response.headers["Cache-Control"]="no-store" if path.startswith("/api/") else "private, no-cache"
    if COOKIE_SECURE: response.headers["Strict-Transport-Security"]="max-age=31536000; includeSubDomains"
    return response

@app.post("/api/auth/register")
def register(x:RegisterRequest, response:Response, request:Request):
    auth_rate_limit("register:"+request.client.host,5)
    email=x.email.strip().lower()
    if "@" not in email or email.startswith("@") or email.endswith("@"): raise HTTPException(400,"请输入有效邮箱")
    if not ALLOW_OPEN_SIGNUP and (not INVITE_CODE or not hmac.compare_digest(x.invite_code,INVITE_CODE)):
        raise HTTPException(403,"内测注册需要有效邀请码")
    uid=str(uuid.uuid4())
    try:
        with auth_conn() as c: c.execute("INSERT INTO users(id,email,password_hash,created_at) VALUES(?,?,?,?)",(uid,email,password_hash(x.password),ts()))
    except sqlite3.IntegrityError: raise HTTPException(409,"该邮箱已注册")
    try:
        tenant_token=TENANT_DB.set(DATA_DIR/"users"/(uid+".sqlite3"))
        try: init()
        finally: TENANT_DB.reset(tenant_token)
    except Exception:
        with auth_conn() as c: c.execute("DELETE FROM users WHERE id=?",(uid,))
        raise
    token=secrets.token_urlsafe(48)
    with auth_conn() as c:
        c.execute("DELETE FROM sessions WHERE expires_at < ?",(time.time(),))
        c.execute("INSERT INTO sessions VALUES(?,?,?,?)",(token_digest(token),uid,time.time()+SESSION_DAYS*86400,ts()))
    response.set_cookie(SESSION_COOKIE,token,max_age=SESSION_DAYS*86400,httponly=True,secure=COOKIE_SECURE,samesite="lax",path="/")
    return {"authenticated":True,"user":{"id":uid,"email":email}}

@app.post("/api/auth/login")
def login(x:LoginRequest,response:Response,request:Request):
    auth_rate_limit("login:"+request.client.host+":"+x.email.strip().lower(),8)
    email=x.email.strip().lower()
    with auth_conn() as c: row=c.execute("SELECT * FROM users WHERE email=?",(email,)).fetchone()
    if not row or row["status"]!="active" or not password_valid(x.password,row["password_hash"]):
        raise HTTPException(401,"邮箱或密码不正确")
    token=secrets.token_urlsafe(48)
    with auth_conn() as c:
        c.execute("DELETE FROM sessions WHERE expires_at < ?",(time.time(),))
        c.execute("INSERT INTO sessions VALUES(?,?,?,?)",(token_digest(token),row["id"],time.time()+SESSION_DAYS*86400,ts()))
    response.set_cookie(SESSION_COOKIE,token,max_age=SESSION_DAYS*86400,httponly=True,secure=COOKIE_SECURE,samesite="lax",path="/")
    return {"authenticated":True,"user":{"id":row["id"],"email":email}}

@app.post("/api/auth/logout")
def logout(request:Request,response:Response):
    token=request.cookies.get(SESSION_COOKIE)
    if token:
        with auth_conn() as c: c.execute("DELETE FROM sessions WHERE token_hash=?",(token_digest(token),))
    response.delete_cookie(SESSION_COOKIE,path="/",httponly=True,secure=COOKIE_SECURE,samesite="lax")
    return {"authenticated":False}

@app.get("/api/auth/me")
def me(request:Request):
    user=session_user(request.cookies.get(SESSION_COOKIE))
    if not user: raise HTTPException(401,"请先登录")
    return {"authenticated":True,"user":user}

def profile(): return query("SELECT * FROM profile WHERE id=1")[0]
def call_model(msgs, temperature=0.3):
    if not KEY: return None, "未配置模型 API Key。请复制 .env.example 为 .env 并填写 MODEL_API_KEY。"
    body = json.dumps({"model": MODEL, "messages": msgs, "temperature": temperature}).encode()
    req = Request(URL + "/chat/completions", data=body,
                  headers={"Content-Type":"application/json","Authorization":"Bearer "+KEY}, method="POST")
    try:
        with urlopen(req, timeout=90) as r:
            return json.loads(r.read())["choices"][0]["message"]["content"], None
    except HTTPError as e: return None, f"模型服务错误 HTTP {e.code}: {e.read().decode(errors='replace')[:800]}"
    except (URLError, TimeoutError, KeyError, ValueError) as e: return None, "连接模型服务失败：" + str(e)

def embed_text(text):
    if not KEY: return None
    body=json.dumps({"model":EMBED_MODEL,"input":text}).encode()
    req=Request(URL+"/embeddings",data=body,headers={"Content-Type":"application/json","Authorization":"Bearer "+KEY},method="POST")
    try:
        with urlopen(req,timeout=45) as r: return json.loads(r.read())["data"][0]["embedding"]
    except Exception: return None

def store_embedding(memory_id, content):
    vec=embed_text(content)
    if vec is not None:
        run("INSERT OR REPLACE INTO memory_embeddings VALUES(?,?,?,?)",
            (memory_id,json.dumps(vec),EMBED_MODEL,ts()))

def cosine(a,b):
    dot=sum(x*y for x,y in zip(a,b)); na=math.sqrt(sum(x*x for x in a)); nb=math.sqrt(sum(y*y for y in b))
    return dot/(na*nb) if na and nb else 0.0

def retrieve_memories(text, limit=8):
    rows=query("SELECT * FROM memories ORDER BY created_at DESC LIMIT 500")
    qvec=embed_text(text)
    if qvec is not None:
        scored=[]
        for m in rows:
            e=query("SELECT embedding_json FROM memory_embeddings WHERE memory_id=?",(m["id"],))
            if e:
                try: score=cosine(qvec,json.loads(e[0]["embedding_json"]))
                except Exception: score=0
                scored.append((score,m))
        if scored:
            scored.sort(key=lambda x:x[0],reverse=True)
            return [m for s,m in scored[:limit] if s>0.18], "semantic"
    # Reliable fallback when embedding service is unavailable or old records have no vectors.
    words=[w.strip("，。！？、,.!?：:；;()（） ") for w in text.split() if len(w.strip())>=2]
    ranked=sorted([(sum(w in m["content"] for w in words),m) for m in rows],key=lambda z:z[0],reverse=True)
    return [m for score,m in ranked if score>0][:limit], "keyword"

def detect_conflict(content):
    # Conservative heuristic: surface similar/overlapping statements for human review; never auto-delete.
    tokens=set(content.lower().split())
    if not tokens: return False, ""
    candidates=query("SELECT content FROM memories ORDER BY created_at DESC LIMIT 200")
    for item in candidates:
        old=item["content"]
        old_tokens=set(old.lower().split())
        overlap=len(tokens & old_tokens)/max(1,len(tokens | old_tokens))
        if overlap >= 0.35 and old.strip()!=content.strip():
            return True, "与已有记忆存在较高文本重合，请人工判断是补充、重复还是观点变化。候选原文："+old[:300]
    return False, ""

@app.get("/")
def index(): return FileResponse(BASE/"static"/"index.html")
@app.get("/api/health")
def health(): return {"status":"ok","version":"0.5.1","model_configured":bool(KEY),"embedding_configured":bool(KEY),"database":"sqlite-per-user","deployment":"cloud-beta-ready"}
@app.get("/api/dashboard")
def dashboard():
    return {"memory_count":query("SELECT COUNT(*) n FROM memories")[0]["n"],
      "open_task_count":query("SELECT COUNT(*) n FROM tasks WHERE status!='done'")[0]["n"],
      "feedback_count":query("SELECT COUNT(*) n FROM feedback")[0]["n"],
      "pending_memory_proposals":query("SELECT COUNT(*) n FROM memory_proposals WHERE status='pending'")[0]["n"],
      "pending_growth_proposals":query("SELECT COUNT(*) n FROM growth_proposals WHERE status='pending'")[0]["n"],
      "memories":query("SELECT * FROM memories ORDER BY created_at DESC LIMIT 5"),
      "tasks":query("SELECT * FROM tasks WHERE status!='done' ORDER BY created_at DESC LIMIT 8")}

@app.get("/api/memories")
def memories(): return query("SELECT * FROM memories ORDER BY created_at DESC")
@app.post("/api/memories")
def add_memory(x:Memory):
    i=str(uuid.uuid4()); run("INSERT INTO memories VALUES(?,?,?,?,?)",(i,x.content,x.category,x.source,ts()))
    store_embedding(i,x.content)
    return {"id":i,"saved":True}
@app.delete("/api/memories/{i}")
def del_memory(i:str):
    run("DELETE FROM memories WHERE id=?",(i,)); return {"deleted":True}

@app.get("/api/memory-proposals")
def get_memory_proposals(status:str="pending"):
    if status not in ("pending","approved","rejected","all"): raise HTTPException(400,"invalid status")
    if status=="all": return query("SELECT * FROM memory_proposals ORDER BY created_at DESC")
    return query("SELECT * FROM memory_proposals WHERE status=? ORDER BY created_at DESC",(status,))

@app.post("/api/memory-proposals/generate")
def generate_memory_proposals():
    msgs=query("SELECT id,role,content FROM messages ORDER BY created_at DESC LIMIT 24")
    msgs.reverse()
    if not msgs: raise HTTPException(400,"暂无对话记录可供提取")
    transcript="\n".join(f"{m['role']}: {m['content']}" for m in msgs)
    prompt="""从以下对话中提取值得长期保存的、明确属于用户的稳定事实/偏好/目标/原则/经验/决策。
只提取用户明确说过的内容；不要把助手推测写成用户事实。短期问题、一次性内容、敏感信息不要提取。
仅输出 JSON 数组，每项字段为 content, category, confidence。category 只能是偏好/目标/原则/经验/决策/想法；confidence 为 0 到 1。
若没有适合的内容，输出 []。"""
    raw,err=call_model([{"role":"system","content":prompt},{"role":"user","content":transcript}],0.1)
    if err: raise HTTPException(503,err)
    try:
        parsed=json.loads(raw[raw.find("["):raw.rfind("]")+1])
        if not isinstance(parsed,list): raise ValueError()
    except Exception: raise HTTPException(502,"模型未返回可解析的 JSON 候选列表")
    created=[]
    ids=json.dumps([m["id"] for m in msgs])
    for item in parsed[:12]:
        content=str(item.get("content","")).strip()
        if not content: continue
        category=str(item.get("category","想法"))
        if category not in ("偏好","目标","原则","经验","决策","想法"): category="想法"
        try: confidence=max(0,min(1,float(item.get("confidence",0.5))))
        except Exception: confidence=0.5
        conflict,note=detect_conflict(content)
        pid=str(uuid.uuid4())
        run("INSERT INTO memory_proposals VALUES(?,?,?,?,?,?,?,?,?,?,?)",
            (pid,content,category,"对话自动提取",confidence,ids,int(conflict),note,"pending",ts(),None))
        created.append({"id":pid,"content":content,"category":category,"confidence":confidence,"conflict_flag":conflict,"conflict_note":note})
    return {"created":created,"count":len(created)}

@app.post("/api/memory-proposals/{pid}/decision")
def decide_memory_proposal(pid:str,x:ProposalDecision):
    p=query("SELECT * FROM memory_proposals WHERE id=?",(pid,))
    if not p: raise HTTPException(404,"proposal not found")
    if p[0]["status"]!="pending": raise HTTPException(409,"proposal already reviewed")
    if x.decision=="approve":
        mid=str(uuid.uuid4())
        run("INSERT INTO memories VALUES(?,?,?,?,?)",(mid,p[0]["content"],p[0]["category"],"用户确认的对话提取",ts()))
        store_embedding(mid,p[0]["content"])
        run("UPDATE memory_proposals SET status='approved',reviewed_at=? WHERE id=?",(ts(),pid))
        return {"approved":True,"memory_id":mid}
    if x.decision=="reject":
        run("UPDATE memory_proposals SET status='rejected',reviewed_at=? WHERE id=?",(ts(),pid))
        return {"rejected":True}
    raise HTTPException(400,"decision must be approve or reject")


class Project(BaseModel):
    title: str = Field(min_length=1, max_length=200)
    description: str = Field(default="", max_length=5000)
class DecomposeRequest(BaseModel):
    goal: str = Field(min_length=1, max_length=3000)
@app.get("/api/projects")
def projects(): return query("SELECT * FROM projects ORDER BY updated_at DESC")
@app.post("/api/projects")
def add_project(x:Project):
    i=str(uuid.uuid4()); run("INSERT INTO projects VALUES(?,?,?,?,?,?)",(i,x.title,x.description,"active",ts(),ts())); return {"id":i,"created":True}
@app.patch("/api/projects/{i}")
def update_project(i:str,status:str):
    if status not in ("active","paused","done"): raise HTTPException(400,"invalid status")
    run("UPDATE projects SET status=?,updated_at=? WHERE id=?",(status,ts(),i)); return {"updated":True}
@app.delete("/api/projects/{i}")
def delete_project(i:str):
    run("DELETE FROM projects WHERE id=?",(i,)); return {"deleted":True}
@app.post("/api/projects/decompose")
def decompose_project(x:DecomposeRequest):
    prompt="你是用户的私人项目秘书。把目标拆成 3-8 个可执行任务，优先给出明确动词和可验收结果。仅输出 JSON 数组，每项包含 title 和 priority（紧急/重要/普通）。不要编造截止日期。"
    raw,err=call_model([{"role":"system","content":prompt},{"role":"user","content":x.goal}],0.2)
    if err: raise HTTPException(503,err)
    try:
        arr=json.loads(raw[raw.find("["):raw.rfind("]")+1])
        if not isinstance(arr,list): raise ValueError()
    except Exception: raise HTTPException(502,"模型未返回有效任务列表")
    made=[]
    for item in arr[:8]:
        title=str(item.get("title","")).strip()
        if not title: continue
        priority=str(item.get("priority","普通")); priority=priority if priority in ("紧急","重要","普通") else "普通"
        tid=str(uuid.uuid4()); run("INSERT INTO tasks VALUES(?,?,?,?,?)",(tid,title,priority,"todo",ts())); made.append({"id":tid,"title":title,"priority":priority})
    return {"created":made,"count":len(made)}
@app.get("/api/briefing")
def daily_briefing():
    open_tasks=query("SELECT title,priority,status FROM tasks WHERE status!='done' ORDER BY CASE priority WHEN '紧急' THEN 0 WHEN '重要' THEN 1 ELSE 2 END,created_at LIMIT 20")
    active_projects=query("SELECT title,description,status FROM projects WHERE status='active' ORDER BY updated_at DESC LIMIT 10")
    pending=query("SELECT COUNT(*) n FROM memory_proposals WHERE status='pending'")[0]["n"]
    payload={"open_tasks":open_tasks,"active_projects":active_projects,"pending_memory_reviews":pending}
    if KEY:
        raw,err=call_model([{"role":"system","content":"你是 MY AI 私人秘书。根据给定真实数据生成简洁中文每日简报：先列今天最值得推进的三件事，再指出可能的阻塞；不得虚构任务、日期或完成状态。"},{"role":"user","content":json.dumps(payload,ensure_ascii=False)}],0.2)
        if not err: return {"briefing":raw,"data":payload,"generated_by_ai":True}
    lines=["今日简报（规则生成）", "优先处理：" + ("；".join(t["title"] for t in open_tasks[:3]) if open_tasks else "目前没有未完成任务"), "进行中的项目：" + ("；".join(p["title"] for p in active_projects) if active_projects else "暂无"), f"待审核记忆：{pending} 条"]
    return {"briefing":"\n".join(lines),"data":payload,"generated_by_ai":False}

@app.get("/api/tasks")
def tasks(): return query("SELECT * FROM tasks ORDER BY created_at DESC")
@app.post("/api/tasks")
def add_task(x:Task):
    i=str(uuid.uuid4()); run("INSERT INTO tasks VALUES(?,?,?,?,?)",(i,x.title,x.priority,"todo",ts())); return {"id":i}
@app.patch("/api/tasks/{i}")
def patch_task(i:str,status:str):
    if status not in ("todo","done"): raise HTTPException(400,"invalid status")
    run("UPDATE tasks SET status=? WHERE id=?",(status,i)); return {"updated":True}
@app.delete("/api/tasks/{i}")
def del_task(i:str): run("DELETE FROM tasks WHERE id=?",(i,)); return {"deleted":True}

@app.get("/api/profile")
def get_profile(): return profile()
@app.put("/api/profile")
def put_profile(x:Profile):
    old=profile()
    run("INSERT INTO profile_versions VALUES(?,?,?,?,?,?)",
        (str(uuid.uuid4()),old["principles"],old["workstyle"],old["collaboration"],"用户手动修改前快照",ts()))
    run("UPDATE profile SET principles=?,workstyle=?,collaboration=?,updated_at=? WHERE id=1",
        (x.principles,x.workstyle,x.collaboration,ts()))
    return {"saved":True}
@app.get("/api/profile/versions")
def profile_versions(): return query("SELECT * FROM profile_versions ORDER BY created_at DESC")
@app.post("/api/profile/versions/{vid}/restore")
def restore_profile(vid:str):
    v=query("SELECT * FROM profile_versions WHERE id=?",(vid,))
    if not v: raise HTTPException(404,"version not found")
    old=profile()
    run("INSERT INTO profile_versions VALUES(?,?,?,?,?,?)",
        (str(uuid.uuid4()),old["principles"],old["workstyle"],old["collaboration"],"回滚前自动快照",ts()))
    run("UPDATE profile SET principles=?,workstyle=?,collaboration=?,updated_at=? WHERE id=1",
        (v[0]["principles"],v[0]["workstyle"],v[0]["collaboration"],ts()))
    return {"restored":True}

@app.get("/api/feedback")
def get_feedback(): return query("SELECT * FROM feedback ORDER BY created_at DESC")
@app.post("/api/feedback")
def add_feedback(x:Feedback):
    i=str(uuid.uuid4()); run("INSERT INTO feedback VALUES(?,?,?,?,?)",(i,x.helpful,x.correction,x.next_time,ts()))
    # Feedback is not silently applied. Create a reviewable suggestion only when correction/next-time is present.
    text_to_use=(x.correction+"\n"+x.next_time).strip()
    if text_to_use:
        field="collaboration"
        run("INSERT INTO growth_proposals VALUES(?,?,?,?,?,?,?,?)",
            (str(uuid.uuid4()),field,text_to_use,"根据用户反馈生成，需用户审核后才应用",i,"pending",ts(),None))
    return {"saved":True,"id":i}

@app.get("/api/growth-proposals")
def growth_proposals(status:str="pending"):
    if status=="all": return query("SELECT * FROM growth_proposals ORDER BY created_at DESC")
    return query("SELECT * FROM growth_proposals WHERE status=? ORDER BY created_at DESC",(status,))
@app.post("/api/growth-proposals/{pid}/decision")
def decide_growth(pid:str,x:ProposalDecision):
    p=query("SELECT * FROM growth_proposals WHERE id=?",(pid,))
    if not p: raise HTTPException(404,"proposal not found")
    if p[0]["status"]!="pending": raise HTTPException(409,"proposal already reviewed")
    if x.decision=="approve":
        current=profile(); field=p[0]["field"]
        if field not in ("principles","workstyle","collaboration"): raise HTTPException(400,"invalid field")
        values={k:current[k] for k in ("principles","workstyle","collaboration")}
        values[field]=(values[field]+"\n"+p[0]["proposed_value"]).strip()
        put_profile(Profile(**values))
        run("UPDATE growth_proposals SET status='approved',reviewed_at=? WHERE id=?",(ts(),pid))
        return {"approved":True}
    if x.decision=="reject":
        run("UPDATE growth_proposals SET status='rejected',reviewed_at=? WHERE id=?",(ts(),pid))
        return {"rejected":True}
    raise HTTPException(400,"decision must be approve or reject")

@app.get("/api/actions/permissions")
def action_permissions(): return query("SELECT * FROM action_permissions ORDER BY action_type")
@app.put("/api/actions/permissions/{action_type}")
def set_action_permission(action_type:str,x:ActionPermission):
    row=query("SELECT * FROM action_permissions WHERE action_type=?",(action_type,))
    if not row: raise HTTPException(404,"unknown action type")
    run("UPDATE action_permissions SET enabled=?,updated_at=? WHERE action_type=?",(int(x.enabled),ts(),action_type))
    run("INSERT INTO action_audit VALUES(?,?,?,?,?,?,?)",
        (str(uuid.uuid4()),action_type,"权限设置变更",row[0]["level"],"permission_changed",json.dumps({"enabled":x.enabled},ensure_ascii=False),ts()))
    return {"updated":True}
@app.post("/api/actions/request")
def request_action(x:AuditAction):
    row=query("SELECT * FROM action_permissions WHERE action_type=?",(x.action_type,))
    if not row: raise HTTPException(400,"unknown action type")
    level=row[0]["level"]
    if not row[0]["enabled"]:
        status="blocked_permission_disabled"
    elif level in ("high","critical") and not x.user_approved:
        status="awaiting_explicit_approval"
    else:
        # V0.3 records authorization decisions only; it does not execute external side effects.
        status="authorized_not_executed"
    run("INSERT INTO action_audit VALUES(?,?,?,?,?,?,?)",
        (str(uuid.uuid4()),x.action_type,x.description,level,status,x.detail,ts()))
    return {"status":status,"executed":False,"message":"V0.5 只记录授权判定，不会执行外部操作。"}

@app.get("/api/audit")
def audit(): return query("SELECT * FROM action_audit ORDER BY created_at DESC LIMIT 300")

@app.post("/api/chat")
def chat(x:Chat):
    p=profile()
    rel,method=retrieve_memories(x.message)
    ctx="\n".join(f"- [{m['category']}] {m['content']}" for m in rel) or "没有找到相关的已保存记忆"
    system=f"""你是 MY AI，用户的私人智能助理。准确区分用户明确表达的事实与 AI 推测；不要编造用户经历。
发现记忆冲突时指出并询问，不擅自覆盖。先给结论，再给理由和可执行步骤。未经授权不得声称已执行外部操作。
高影响决策要说明不确定性。任何长期记忆更新必须先形成候选并由用户确认。
用户确认的思维模型：原则={p['principles']}；工作方式={p['workstyle']}；协作偏好={p['collaboration']}
本次相关个人记忆（{method}）：{ctx}"""
    hist=query("SELECT role,content FROM messages ORDER BY created_at DESC LIMIT 10"); hist.reverse()
    answer,error=call_model([{"role":"system","content":system}]+hist+[{"role":"user","content":x.message}])
    if error: answer="我收到了你的消息，但真实模型尚未连接。\n\n"+error+"\n\n你仍可管理个人数据和候选记忆。"
    run("INSERT INTO messages VALUES(?,?,?,?)",(str(uuid.uuid4()),"user",x.message,ts()))
    run("INSERT INTO messages VALUES(?,?,?,?)",(str(uuid.uuid4()),"assistant",answer,ts()))
    return {"answer":answer,"model_used":not bool(error),"retrieved_memories":rel,"retrieval_method":method,"model_error":error}

@app.get("/api/export")
def export():
    return {"memories":memories(),"tasks":tasks(),"profile":profile(),"profile_versions":profile_versions(),
      "feedback":get_feedback(),"memory_proposals":get_memory_proposals("all"),
      "growth_proposals":growth_proposals("all"),"action_permissions":action_permissions(),
      "audit":audit(),"projects":projects(),"messages":query("SELECT * FROM messages ORDER BY created_at"),"exported_at":ts()}
