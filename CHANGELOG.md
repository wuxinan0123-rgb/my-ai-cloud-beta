import os
from pathlib import Path
from tempfile import TemporaryDirectory

# Isolate all test account and user data from a developer's normal database.
_tmp = TemporaryDirectory(prefix="myai-test-")
os.environ["MYAI_DATA_DIR"] = _tmp.name
os.environ["MYAI_INVITE_CODE"] = "test-only-invite"
os.environ["MYAI_COOKIE_SECURE"] = "false"
os.environ["MYAI_ALLOW_OPEN_SIGNUP"] = "false"

from fastapi.testclient import TestClient
from app.main import app


def test_authentication_and_tenant_isolation():
    with TestClient(app) as client:
        assert client.get("/api/health").status_code == 200
        assert client.get("/").status_code == 200
        assert client.get("/api/memories").status_code == 401
        assert client.get("/docs").status_code == 401

        a = client.post("/api/auth/register", json={
            "email": "alice@example.com", "password": "a-strong-test-password", "invite_code": "test-only-invite"
        })
        assert a.status_code == 200
        blocked = client.post("/api/memories", json={"content": "cross-site attempt"}, headers={"Origin": "https://attacker.example"})
        assert blocked.status_code == 403
        assert client.post("/api/memories", json={"content": "Alice private note"}).status_code == 200
        assert len(client.get("/api/memories").json()) == 1
        assert client.post("/api/tasks", json={"title": "Alice private task"}).status_code == 200
        assert client.post("/api/projects", json={"title": "Alice private project", "description": "private"}).status_code == 200
        client.post("/api/auth/logout")

        b = client.post("/api/auth/register", json={
            "email": "bob@example.com", "password": "another-strong-password", "invite_code": "test-only-invite"
        })
        assert b.status_code == 200
        assert client.get("/api/memories").json() == []
        assert client.get("/api/tasks").json() == []
        assert client.get("/api/projects").json() == []
        assert client.get("/api/export").json()["memories"] == []
        client.post("/api/auth/logout")

        login = client.post("/api/auth/login", json={"email": "alice@example.com", "password": "a-strong-test-password"})
        assert login.status_code == 200
        assert client.get("/api/memories").json()[0]["content"] == "Alice private note"
        client.post("/api/auth/logout")
        assert client.get("/api/export").status_code == 401


def test_invite_code_required():
    with TestClient(app) as client:
        r = client.post("/api/auth/register", json={
            "email": "no-invite@example.com", "password": "long-enough-password", "invite_code": "wrong"
        })
        assert r.status_code == 403


def test_security_headers_and_session_revocation():
    with TestClient(app) as client:
        unauth = client.get('/api/memories')
        assert unauth.status_code == 401
        assert unauth.headers['x-content-type-options'] == 'nosniff'
        assert unauth.headers['x-frame-options'] == 'DENY'
        assert unauth.headers['cache-control'] == 'no-store'

        created = client.post('/api/auth/register', json={
            'email': 'charlie@example.com', 'password': 'a-strong-test-password', 'invite_code': 'test-only-invite'
        })
        assert created.status_code == 200
        assert client.get('/api/auth/me').json()['authenticated'] is True
        assert client.post('/api/auth/logout').status_code == 200
        assert client.get('/api/auth/me').status_code == 401
        assert client.get('/api/memories').status_code == 401


def test_static_app_does_not_claim_local_only_mode():
    with TestClient(app) as client:
        page = client.get('/')
        assert page.status_code == 200
        assert '云端内测环境' in page.text
        assert '仍是本地单用户原型' not in page.text
