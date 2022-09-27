### Heroku
- install heroku app
```
% conda create -n py3.9 python=3.9

% conda activate py3.9

% pip install django gunicorn django-on-heroku

% django-admin startproject test_deploy_heroku 

% python -V
python 3.9.13

% vi runtime.txt
python-3.9.13

% vi Profile
web: gunicorn webconfig.wsgi

% pip freeze > requirements.txt

% vi ./webconfig/settings.py
import os
STATIC_ROOT = os.path.join(BASE_DIR, 'static')
import django_on_heroku
django_on_heroku.settings(locals())

% heroku login

% heroku create test-deploy-heroku35

% git remote -v

% git push heroku main

% heroku open

% heroku run bash

~$ python manage.py migrate

~ $ python manage.py createsuperuser
```