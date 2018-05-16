# How to update?

* Commit on push on the `pythonanywhere `branch
* On the bash console from pythonanywhere.com, activate the virtual env (at `.virtualenv/django2/bin/activate`)
* `git pull`
* `pip install -r requirements.txt`
* `python manage.py migrate`
* `python manage.py collectstatic`
* Reload the site from the interface