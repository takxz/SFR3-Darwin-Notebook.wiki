Pour lancer les covering : 

1. Backend : 
    - Se potitionner dans le dossier BackEnd
    - Faire un `npm install`
    - Executer `npm run test:coverage:html`
    - Un dossier `coverage/`va être créé à l'intérieur un fichier `index.html` à lancer pour pouvoir voir les stats

2. FrontEnd : 
    - Se potitionner dans le dossier FrontEnd
    - Faire un `npm install`
    - Executer `npm run test:coverage:html`
    - Un dossier `coverage/`va être créé à l'intérieur un dossier `lcov-report/` un fichier `index.html` à lancer pour pouvoir voir les stats

3. PythonApi : 
    - Se potitionner dans le dossier PythonApi
    - Faire un `pip install coverage`
    - Executer `coverage run -m pytest tests/ --tb=short`
    - Executer `coverage report`
    - Executer `coverage html`
    - Un dossier `htmlcov/`va être créé à l'intérieur un fichier `index.html` à lancer pour pouvoir voir les stats