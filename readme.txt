python -m venv myprojectenv
myprojectenv\Scripts\activate.bat
pip install Django
django-admin startproject mysite
cd mysite
python manage.py migrate
python manage.py runserver