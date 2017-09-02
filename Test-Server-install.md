# OnlineJudge Test Server Installation

# Introduction

Pick a directory to install the service like `/home/`.

If you are not user `root`, add `sudo` before following commands.

Test on Linux 3.19.0-33-generic #38~14.04.1-Ubuntu

## Download Source Code & Config

```
git clone https://github.com/Bluefissure/OnlineJudge.git
git clone https://github.com/lodevil/Lo-runner.git
cd Lo-runner && sudo ./setup.py build && sudo ./setup.py install && cd ..
```

Edit `/home/OnlineJudge/OnlineJudge/settings.py` and config your own database user/password.

## Install Requirements
After entering `/home/OnlineJudge/`, run 

`pip install -r requirements.txt`

## Establish Database

Run

```
python manage.py makemigrations
python manage.py migrate
```

## Start Message_queue
Run `./manage.py celeryd -l debug`

## Start web_server
Run `python manage.py runserver` and access via http://127.0.0.1:8000/




