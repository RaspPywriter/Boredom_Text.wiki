Jinja is a templating language that is used with flask. 

### Variables

There are variables in Jinja that are evaluated in HTML. The variables are inside {%...%}.

### Base Page
One aspect of Jinja, is that you create a base.html page that is used as the background for all the pages. 

#### To create a header:
{% block header %}
{% endblock %}

#### To create a footer:
{% block footer %}
{% endblock %}

### Template Pages
The template pages are extensions of the base page. The templates are pages for the 
render_template(). This function must have a template name. 
Templates usually take advantage of inheritance, which includes a single base template that defines the basic structure of all subsequent child templates. You use the tags {% extends %} and {% block %} to implement inheritance.