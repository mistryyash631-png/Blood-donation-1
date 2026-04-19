# Blood Donation Website

## Folder Structure

```
Blood-donation/
├── backend/       ← Django backend (Render Web Service par deploy karo)
│   ├── manage.py
│   ├── requirements.txt
│   ├── build.sh
│   ├── render.yaml
│   ├── config/
│   └── contacts/
│
└── frontend/      ← HTML/CSS/JS (Render Static Site par deploy karo)
    ├── index.html
    ├── Contact.html
    ├── find donor.html
    ├── register as donor.html
    ├── Request Blood.html
    ├── admin panel.html
    └── _redirects
```

## Render Deploy Settings

### Backend (Web Service)
- Root Directory: `backend`
- Build Command: `./build.sh`
- Start Command: `gunicorn config.wsgi:application`

### Frontend (Static Site)
- Root Directory: `frontend`
- Publish Directory: `.`

## Environment Variables (Backend)
- DJANGO_SECRET_KEY: (random string)
- DJANGO_DEBUG: false
- DJANGO_ALLOWED_HOSTS: your-backend.onrender.com
- DJANGO_CORS_ALLOWED_ORIGINS: https://your-frontend.onrender.com
- DJANGO_CSRF_TRUSTED_ORIGINS: https://your-backend.onrender.com
