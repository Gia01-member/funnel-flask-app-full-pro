# Funnel Flask App (Full Pro)

- UI（計算フォーム）
- CSV出力
- PDF出力（NotoSansJPで日本語OK）
- ロゴ挿入（static/logo.png を置換）
- Render/Gunicorn対応（wsgi.py）

## Deploy (Render)
Build: pip install -r requirements.txt
Start: gunicorn wsgi:app
