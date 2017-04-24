```
deptos -->   
         |-> departamentos --> __pycache__
         |                   | -> migrations
         |                   | -> static --> css --> *.css
         |                   | -> __init__.py
         |                   | -> admin.py
         |                   | -> urls.py
         |                   | -> models.py
         |                   | -> tests.py
         |                   | -> views.py
         |
         |
         |-> deptos --> __pycache__
         |            | -> __init__.py
         |            | -> settings.py
         |            | -> urls.py
         |            | -> wsgi.py
         |
         |-> usuarios --> __pycache__
         |              | -> migrations
         |              | -> static --> css --> *.css
         |              | -> __init__.py
         |              | -> admin.py
         |              | -> urls.py
         |              | -> models.py
         |              | -> tests.py
         |              | -> views.py
         |
         |-> templates --> departamentos --> *.html
                         | -> usuarios --> *.html
                         | -> otra app --> *.html
```