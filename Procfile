web: python manage.py migrate --noinput && (python manage.py collectstatic --noinput || true) && python manage.py push_appointments_to_meeda && gunicorn config.wsgi
