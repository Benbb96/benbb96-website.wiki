# How to update?

* Commit changes (prefer **squashing**) and push on the `pythonanywhere` branch
* On the bash console from [pythonanywhere.com](https://www.pythonanywhere.com/user/benbb96/), activate the virtual env  
`source .virtualenvs/django2/bin/activate`
* `cd benbb96`
* `git pull`
* `pip install -r requirements/prod.txt`
* `python manage.py migrate`
* `python manage.py collectstatic --noinput`
* Update the [secrets.json](https://www.pythonanywhere.com/user/benbb96/files/home/benbb96/benbb96/secrets.json?edit) if secret settings has been added or updated
* Reload the site from the web interface of pythonanywhere