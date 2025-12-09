Quelles   automatisations avez-vous mis en place ? Au niveau déploiement, test, etc… ?
--
Quels outils utiles avez-vous   utilisés pour gérer votre projet ? Comment ?
(En lien avec le cours de gestion de projet.)

# Automisation/lien avec gestion de projet
On a utilisé des actions github pour automatisé les tests a chaque pr vers le main.

Voici une example des tests CI en fonctionnement:

<img width="798" height="625" alt="image" src="https://github.com/user-attachments/assets/1f9cb542-c853-4cf6-a9e4-aa3070a39939" />

Voici notre pipline Github Actions:

```
name: Full CI Pipeline

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

jobs:

  ###########################################
  # FRONTEND – RUN JEST TESTS
  ###########################################
  frontend-tests:
    runs-on: ubuntu-latest
    name: Run Frontend (Jest) tests

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 18

      - name: Install frontend test dependencies
        working-directory: ./tests/tristan
        run: npm install

      - name: Run Jest tests
        working-directory: ./tests/tristan
        run: npm test -- --ci


  ###########################################
  # BACKEND – RUN FASTAPI TESTS
  ###########################################
  backend-tests:
    runs-on: ubuntu-latest
    name: Run Backend (FastAPI) tests

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: "3.11"

      - name: Install backend dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pytest pytest-asyncio httpx freezegun
          pip install -r Backend/requirements.txt

      # Ensure Python can import main.py from Backend/app
      - name: Add Backend/app to PYTHONPATH
        run: echo "PYTHONPATH=${PYTHONPATH}:$GITHUB_WORKSPACE/Backend/app" >> $GITHUB_ENV

      - name: Run FastAPI unit tests
        working-directory: ./tests/thomasgirboux
        run: pytest -q
```