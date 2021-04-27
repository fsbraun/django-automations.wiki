# Automations

In Django, a model is the single, definitive source of information about your data. View encapsulate the logic responsible for processing a user’s request and for returning the response. Templates are used to create HTML from views. Forms define how model instances can be edited and created.

Automations describe (business) processes that define what model manipulations or form interactions have to be executed to reach a specific goal in your applications. Automations glue together different parts of your Django project while keeping all required code in one place. Just like models live in `models.py`, views in `views.py`, forms in `forms.py` automations live in an apps's `automations.py`.

