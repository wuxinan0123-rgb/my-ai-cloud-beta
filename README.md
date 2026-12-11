# Persistent data directory. In cloud deployment, mount a persistent disk here.
MYAI_DATA_DIR=./data

# Invite-only beta: set a long random invite code in the hosting provider's secret manager.
MYAI_INVITE_CODE=replace-with-a-long-random-invite-code
MYAI_ALLOW_OPEN_SIGNUP=false

# Cookies must be secure on HTTPS production deployments.
MYAI_COOKIE_SECURE=true
MYAI_SESSION_DAYS=30

# Model API credentials stay server-side; never put them in browser code.
MODEL_API_KEY=
MODEL_BASE_URL=https://api.openai.com/v1
MODEL_NAME=gpt-4.1-mini
EMBEDDING_MODEL=text-embedding-3-small
