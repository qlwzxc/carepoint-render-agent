# CarePoint Render Agent — Reusable Request Templates

This file contains a set of Render API request templates that can be reused to deploy and manage any Render Web Service. Replace the placeholders before use.

## Placeholders

| Placeholder | Description | Example |
|---|---|---|
| `<REPO_URL>` | GitHub repository URL (https://github.com/owner/repo) | `https://github.com/qlwzxc/carepoint-render-agent` |
| `<SERVICE_NAME>` | Render Web Service name | `carepoint-render-agent` |
| `<BRANCH>` | Deployment branch | `main` |
| `<APP_URL>` | Deployed application URL | `https://carepoint-render-agent.onrender.com` |
| `<SERVICE_ID>` | Render service ID (from create response) | `srv-dcdh14etlv9c73f7kqcg` |
| `<OWNER_ID>` | Render user/organization ID (from `/v1/users`) | `tea-db57m1ks728c73c4sqg0` |

---

## 1. Get Render Owner ID

```bash
curl -s -H "Authorization: Bearer $RENDER_API_KEY" https://api.render.com/v1/users
```
**Output:** JSON with `id` field (e.g., `"id":"usr-db57m1ks728c73c4sqn0"`). Use this as `<OWNER_ID>` when creating a service.

---

## 2. Create Web Service on Render

```bash
curl -X POST "https://api.render.com/v1/services" \
  -H "Authorization: Bearer $RENDER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "web_service",
    "name": "<SERVICE_NAME>",
    "env": "docker",
    "plan": "free",
    "repo": "<REPO_URL>",
    "branch": "<BRANCH>",
    "ownerId": "<OWNER_ID>",
    "serviceDetails": {
      "buildPlan": "starter",
      "cache": { "profile": "no-cache" },
      "env": "docker",
      "envSpecificDetails": {
        "dockerCommand": "",
        "dockerContext": ".",
        "dockerfilePath": "./Dockerfile"
      },
      "healthCheckPath": "",
      "ipAllowList": [ { "cidrBlock": "0.0.0.0/0", "description": "everywhere" } ],
      "maintenanceMode": { "enabled": false, "uri": "" },
      "numInstances": 1,
      "openPorts": [],
      "plan": "free",
      "previews": { "generation": "off" },
      "pullRequestPreviewsEnabled": "no",
      "region": "oregon",
      "renderSubdomainPolicy": "enabled",
      "runtime": "docker"
    }
  }'
```

**Response** contains:
- `service.id` → use as `<SERVICE_ID>` for subsequent calls
- `service.url` → public URL (e.g., `https://<SERVICE_NAME>.onrender.com`)

---

## 3. Poll Until Deployment is Live

```bash
SERVICE_ID="srv-dcdh14etlv9c73f7kqcg"
for i in $(seq 1 30); do
  STATUS=$(curl -s -H "Authorization: Bearer $RENDER_API_KEY" \
    https://api.render.com/v1/services/$SERVICE_ID | python3 -c \
    "import sys,json; print(json.load(sys.stdin)['service']['serviceDetails'].get('healthCheckStatus','pending'))")
  echo "Check $i: $STATUS"
  if [ "$STATUS" = "live" ]; then
    echo "Deployment live!"
    break
  fi
  sleep 10
done
```

---

## 4. Check /health Endpoint

```bash
APP_URL="https://<SERVICE_NAME>.onrender.com"
curl -s "$APP_URL/health" | python3 -m json.tool
```

**Expected healthy response:**
```json
{
  "application": "CarePoint",
  "database": "ok",
  "status": "healthy",
  "uptime_seconds": 4
}
```

---

## 5. Check /metrics Endpoint

```bash
curl -s "$APP_URL/metrics"
```

**Output:** Prometheus-format metrics (Flask + prometheus-client metrics).

---

## 6. Restart Service

```bash
SERVICE_ID="srv-dcdh14etlv9c73f7kqcg"
curl -X POST "https://api.render.com/v1/services/$SERVICE_ID/restart" \
  -H "Authorization: Bearer $RENDER_API_KEY"
```

---

## Quick Reference Cheat Sheet

| Action | Command |
|---|---|
| Get owner ID | `curl -sH "Authorization: Bearer $RENDER_API_KEY" https://api.render.com/v1/users` |
| Create service | See template in §2 |
| Wait for live | Loop §3 with your `<SERVICE_ID>` |
| Health check | `curl -s <APP_URL>/health` |
| Metrics | `curl -s <APP_URL>/metrics` |
| Restart | `curl -X POST "https://api.render.com/v1/services/<SERVICE_ID>/restart"` |