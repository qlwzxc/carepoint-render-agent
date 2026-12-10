# CarePoint - веб-приложение для управления записями на приём.

## 1. Исходный код проекта
GitHub-репозиторий: https://github.com/qlwzxc/care_point

## 2. Развёрнутое приложение
Публичная ссылка: https://carepoint-cicd-monitoring.onrender.com/

## 3. Проверка работоспособности
Health-check: https://carepoint-cicd-monitoring.onrender.com/health

## 4. Метрики приложения
Метрики в формате Prometheus: https://carepoint-cicd-monitoring.onrender.com/metrics

## 5. Сборка и CI/CD
Результаты автоматической проверки и сборки, включая артефакт `carepoint-docker-image`, доступны во вкладке Actions репозитория:

https://github.com/qlwzxc/care_point/actions

Артефакт сборки: `carepoint-docker-image` (47,6 МБ).

## 6. Используемые технологии
- Python и Flask
- SQLite
- Docker
- GitHub Actions
- Render
- Метрики Prometheus

---

## Quick Start

Deploy and verify the app on Render in 3 steps:

### 1. Deploy to Render

```bash
# 1. Set your Render API key
export RENDER_API_KEY=rnd_YourKeyHere

# 2. Create the Web Service (replace placeholders)
SERVICE_NAME="carepoint-render-agent"
REPO_URL="https://github.com/qlwzxc/carepoint-render-agent"
BRANCH="main"
OWNER_ID=$(curl -s -H "Authorization: Bearer $RENDER_API_KEY" https://api.render.com/v1/users | python3 -c "import sys,json; print(json.load(sys.stdin)['id'])")

curl -X POST "https://api.render.com/v1/services" \
  -H "Authorization: Bearer $RENDER_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{
    \"type\": \"web_service\",
    \"name\": \"$SERVICE_NAME\",
    \"env\": \"docker\",
    \"plan\": \"free\",
    \"repo\": \"$REPO_URL\",
    \"branch\": \"$BRANCH\",
    \"ownerId\": \"$OWNER_ID\",
    \"serviceDetails\": {
      \"buildPlan\": \"starter\",
      \"cache\": { \"profile\": \"no-cache\" },
      \"env\": \"docker\",
      \"envSpecificDetails\": {
        \"dockerCommand\": \"\",
        \"dockerContext\": \".\",
        \"dockerfilePath\": \"./Dockerfile\"
      },
      \"healthCheckPath\": \"\",
      \"ipAllowList\": [ { \"cidrBlock\": \"0.0.0.0/0\", \"description\": \"everywhere\" } ],
      \"maintenanceMode\": { \"enabled\": false, \"uri\": \"\" },
      \"numInstances\": 1,
      \"openPorts\": [],
      \"plan\": \"free\",
      \"previews\": { \"generation\": \"off\" },
      \"pullRequestPreviewsEnabled\": \"no\",
      \"region\": \"oregon\",
      \"renderSubdomainPolicy\": \"enabled\",
      \"runtime\": \"docker\"
    }
  }"
```

### 2. Wait for deployment & check /health

```bash
# Poll until live (see PROMPTS.md for full template)
for i in $(seq 1 30); do
  STATUS=$(curl -s -H "Authorization: Bearer $RENDER_API_KEY" \
    https://api.render.com/v1/services/${SERVICE_NAME,,} | python3 -c \
    "import sys,json; print(json.load(sys.stdin)['service']['serviceDetails'].get('healthCheckStatus','pending'))")
  echo "Check $i: $STATUS"
  [ "$STATUS" = "live" ] && break
  sleep 10
done

# Health check
curl -s https://${SERVICE_NAME}.onrender.com/health | python3 -m json.tool
```

### 3. Check metrics & restart if needed

```bash
# Prometheus metrics
curl -s https://${SERVICE_NAME}.onrender.com/metrics | head -20

# Restart service (from PROMPTS.md)
curl -X POST "https://api.render.com/v1/services/${SERVICE_NAME,,}/restart" \
  -H "Authorization: Bearer $RENDER_API_KEY"
```
