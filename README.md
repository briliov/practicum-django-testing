# Django Testing: YaNote & YaNews

<!-- TECH_STACK:START layout="inline" -->
<p>
  <a href="https://github.com/briliov?tab=repositories&topic=python"><img src="https://raw.githubusercontent.com/briliov/gh-readme-hub/master/assets/badges/python.svg" alt="PYTHON" vspace="4" hspace="3"></a>
  <a href="https://github.com/briliov?tab=repositories&topic=django"><img src="https://raw.githubusercontent.com/briliov/gh-readme-hub/master/assets/badges/django.svg" alt="DJANGO" vspace="4" hspace="3"></a>
  <a href="https://github.com/briliov?tab=repositories&topic=pytest"><img src="https://raw.githubusercontent.com/briliov/gh-readme-hub/master/assets/badges/pytest.svg" alt="PYTEST" vspace="4" hspace="3"></a>
  <a href="https://github.com/briliov?tab=repositories&topic=flake8"><img src="https://raw.githubusercontent.com/briliov/gh-readme-hub/master/assets/badges/flake8.svg" alt="FLAKE8" vspace="4" hspace="3"></a>
  <a href="https://github.com/briliov?tab=repositories&topic=pythonanywhere"><img src="https://raw.githubusercontent.com/briliov/gh-readme-hub/master/assets/badges/pythonanywhere.svg" alt="PYTHONANYWHERE" vspace="4" hspace="3"></a>
</p>
<!-- TECH_STACK:END -->


## Description

This project was developed as part of the **Yandex Practicum** curriculum. The main goal was to master Django application testing using various frameworks and methodologies.

The repository includes two separate applications:

1. **YaNote** — a note-taking service tested with the standard **Unittest** library.

2. **YaNews** — a news portal tested with the **Pytest** framework.

## Purpose

This project serves as a showcase of my Backend QA skills. It demonstrates my ability to write maintainable tests, manage fixtures, and verify complex business logic within real-world Django environments.

## Key Testing Areas

- **Models:** Ensuring correct object creation, string representations, and attribute validation.
- **URLs & Access:** Verifying page availability for anonymous users, authorized users, and content authors.
- **Forms:** Data validation and handling of edge cases in user input.
- **Business Logic:** Testing CRUD operations (Create, Read, Update, Delete) for notes and comments.

## Setup & Installation

###

#### 1. Clone the repository

```bash
git clone https://github.com
cd django_testing
```

#### 2. Create and activate a virtual environment

```bash
python -m venv venv
source venv/bin/activate
```

#### 3. Install dependencies

   ```bash
   pip install -r requirements.txt
   ```

#### 4. Run tests

For **YaNote** (Unittest):

```bash
python manage.py test yanote
```

For **YaNews** (Pytest):

```bash
pytest
```
