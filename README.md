# Iris Flask Render

## Estructura

```bash
iris_flask_render/
├── app.py
├── Procfile
├── requirements.txt
├── models/
│   └── decision_tree_classifier_default_42.sav
└── templates/
    └── index.html
```

## Ejecutar en local

```bash
pip install -r requirements.txt
python app.py
```

O con Gunicorn:

```bash
gunicorn app:app
```

## Importante

Coloca tu modelo entrenado en:

```bash
models/decision_tree_classifier_default_42.sav
```

## Deploy en Render

- Build Command: `pip install -r requirements.txt`
- Start Command: `gunicorn app:app`
