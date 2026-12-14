CAP NHAT BACKEND QUIZ TREN RENDER

1. Thay main.py va requirements.txt trong repository GitHub dang duoc Render ket noi.
2. Dam bao Render Environment co:
   ADMIN_PIN=1806
   AI_CONFIG_PATH=/var/data/ai_config.json
3. Neu muon luu API Key/cau hinh qua cac lan deploy, tao Persistent Disk va mount tai /var/data.
4. Start Command:
   uvicorn main:app --host 0.0.0.0 --port $PORT
5. Commit/push len nhanh dang deploy. Render se tu dong build/deploy neu da bat Auto-Deploy.
6. Sau deploy, kiem tra GET / va POST /api/ai/unlock voi JSON {"pin":"1806"}.

Luu y: endpoint POST /api/ai/unlock da co trong main.py; endpoint GET/POST /api/ai/config va POST /api/ai/test cung da duoc khai bao.
