## Linux

### Requirements

1. `git`: Latest
1. `python`: Minimum version 3.11
1. `pyenv`: Latest

### Install and run

1. `git clone https://github.com/terminus-gps/terminusgps-site & cd terminusgps-site/`
1. `python -m venv .venv`
1. `source .venv/bin/activate`
1. `pip install -r requirements.txt`
1. `python manage.py runserver`

Server will be running [locally](http://localhost:8000/shop) on port `8000`. As of 04/25/2024, the root page is mapped to `/shop`.