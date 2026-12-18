# GreatKart

GreatKart is a Django storefront project. Local development uses SQLite, local static and media files, and a console email backend, so an AWS account or mail server is not needed to run the demo.

## Run locally on Windows

From the project folder, open PowerShell and run:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env-sample .env
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open <http://127.0.0.1:8000/> to view the storefront. The admin site is at <http://127.0.0.1:8000/securelogin/>. Add categories and products in the admin site to populate the store.

The sample environment file is for local development. Set a private `SECRET_KEY` and configure production email, host, database, and storage settings before deploying. Set `USE_S3=True` only when valid AWS credentials and a bucket are configured.
