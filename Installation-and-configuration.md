## Installation and configuration

1. Clone the repository
```
git clone https://github.com/KikyoBRV/ku-polls.git
```
2. Change directory to ku-polls
```
cd ku-polls
```
3. Create virtual environment
```
python -m venv venv
```
4. Activate virtual environment
    On MacOS or Linux:
    ```
    . venv/bin/activate
    ```
    On Windows:
    ```
    venv\Scripts\activate
    ```
5. Install required packages
```
pip install -r requirements.txt
```
6. Set Up the Secret Key 
 - 6.1 open cmd then type "python"
```
python
```
 - 6.2 copy this line and place it in cmd
```
from django.core.management.utils import get_random_secret_key
```
 - 6.3 After that place this one in cmd
```
print(get_random_secret_key())
```
 - 6.4 Now you will get the secret key, copy it and replace value of "SECRET_KEY" in sample.env
On Linux/MacOS:
```
cp sample.env .env
```
On Windows:
```
copy sample.env .env
```
7. Run database migration
```
python manage.py migrate
```
8. Load initial data
```
python manage.py loaddata data/users.json
```
```
python manage.py loaddata data/polls-v4.json
```
9. Run server
```
python manage.py runserver
```
note: if css not show try to use
```
python manage.py runserver --insecure
```


