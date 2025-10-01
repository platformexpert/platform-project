# platform-project
docker understanding project 


Directory structure.

platform-project/
├─ README.md
├─ .env
├─ docker-compose.platform.yml      # core services: registry, nginx, prometheus, grafana
├─ registry/                        # optional config for registry
├─ nginx/
│  └─ nginx.conf
├─ apps/
│  ├─ sample-static/                # example app 1 (static site)
│  │  ├─ Dockerfile.multi
│  │  └─ index.html
│  └─ sample-python/                # example app 2 (python)
│     ├─ app.py
│     ├─ requirements.txt
│     └─ Dockerfile.multi
├─ ci/
│  └─ .github/
│     └─ workflows/
│        └─ ci-cd.yml               # GitHub Actions pipeline
├─ scripts/
│  ├─ deploy.sh                     # simple deploy script (pull & restart)
│  ├─ backup_volumes.sh
│  └─ cleanup_images.sh
└─ docs/
   └─ platform-setup.md

