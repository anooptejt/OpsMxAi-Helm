# OpsMxAi Helm Chart

Deploy OpsMxai (UI and Backend) on Kubernetes using Helm. Source code remains private; this chart references container images only.

## Prerequisites
- Kubernetes 1.24+
- Helm 3.10+
- Container registry with OpsMxai images (UI and Backend)

## Quick Start
1) Clone this repo
```bash
git clone https://github.com/anooptejt/OpsMxAi-Helm.git
cd OpsMxAi-Helm
```

2) Configure values.yaml
- Set `image.ui.repository/tag`
- Set `image.backend.repository/tag`
- Set environment values under `env` (non-sensitive) and `secretEnv` (sensitive)

3) Install
```bash
helm upgrade --install opsmxai ./ -n opsmxai --create-namespace
```

4) (Optional) Ingress
- Set `ingress.enabled: true`
- Set hosts and annotations in `values.yaml`

## Values
Key parameters (non-exhaustive):
- image.ui.repository, image.ui.tag, image.backend.repository, image.backend.tag
- env: NEXTAUTH_URL, UI_BASE_URL, BACKEND_URL, PINECONE_INDEX, PINECONE_HOST, OPENAI_MODEL, OPENAI_EMBED_MODEL, ARGOCD_INSECURE, SPINNAKER_INSECURE, LOCAL_USERNAME
- secretEnv: NEXTAUTH_SECRET, GEMINI_API_KEY, OPENAI_API_KEY, PINECONE_API_KEY, SLACK_SIGNING_SECRET, SLACK_BOT_TOKEN, GH_TOKEN, LOCAL_PASSWORD_HASH, ENCRYPTION_KEY

## Uninstall
```bash
helm uninstall opsmxai -n opsmxai
```

## Notes
- UI container avoids shipping source code at runtime.
- Backend is FastAPI on port 8080; UI on 3000.
- Secrets should be managed via external secret manager in production.
