# Backend heRmes (Django)

La base `db.sqlite3` NO está en el repositorio (contiene el usuario admin).
Para crearla desde cero:

```powershell
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py poblar_uth --json edificios_uth.json   # 23 edificios trazados sobre satélite
python manage.py cargar_accesos                          # puertas (aproximadas de OSM)
python manage.py importar_andadores                      # grafo de andadores para las rutas
python manage.py createsuperuser                         # tu propio admin
python manage.py runserver 0.0.0.0:8000
```

Pruebas: `python manage.py test`

## Publicar en internet (PythonAnywhere, gratis, siempre prendido)

URL final: `https://USUARIO.pythonanywhere.com/api/` (cambia `USUARIO` por tu usuario).

1. Consola **Bash** de PythonAnywhere:
   ```bash
   git clone https://github.com/felixarvizuangel/heRmes.git
   cd heRmes/backend
   mkvirtualenv hermes --python=python3.13
   pip install -r requirements.txt
   python manage.py migrate
   python manage.py poblar_uth --json edificios_uth.json
   python manage.py cargar_accesos
   python manage.py importar_andadores
   python manage.py createsuperuser
   python manage.py collectstatic --noinput
   python -c "import secrets; print(secrets.token_urlsafe(50))"   # copia esta clave
   ```
   (En vez de recrear la base puedes subir tu `db.sqlite3` en la pestaña **Files** a `heRmes/backend/` y solo correr `migrate` y `collectstatic`.)
2. Pestaña **Web** → *Add a new web app* → *Manual configuration* → *Python 3.13*.
3. *Source code*: `/home/USUARIO/heRmes/backend` · *Virtualenv*: `/home/USUARIO/.virtualenvs/hermes`
4. Abre el *WSGI configuration file*, borra todo y pega:
   ```python
   import os, sys
   path = '/home/USUARIO/heRmes/backend'
   if path not in sys.path:
       sys.path.insert(0, path)
   os.environ['DJANGO_SETTINGS_MODULE'] = 'backend_uth.settings'
   os.environ['DJANGO_DEBUG'] = '0'
   os.environ['DJANGO_SECRET_KEY'] = 'PEGA_AQUI_LA_CLAVE'
   os.environ['DJANGO_ALLOWED_HOSTS'] = 'USUARIO.pythonanywhere.com'
   from django.core.wsgi import get_wsgi_application
   application = get_wsgi_application()
   ```
5. *Static files*: `/static/` → `/home/USUARIO/heRmes/backend/staticfiles` y `/media/` → `/home/USUARIO/heRmes/backend/media`
6. *Force HTTPS*: Enabled → botón verde **Reload**.
7. Cada 3 meses: pestaña Web → *Run until 3 months from today* (llega aviso por correo).

Actualizar después de un `git push`: en la consola `cd ~/heRmes && git pull`, luego **Reload**.
