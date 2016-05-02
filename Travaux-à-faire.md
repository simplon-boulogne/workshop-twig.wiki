## Créer une base de template
Vous allez créé un layout de base qui vous permettra d'avoir la même structuration pour vos vues futures qui hériterons de cette base.
Voici un exemple très simpliste d'un layout :

    <!DOCTYPE html>
     <html>
      <head>
       <title>{% block title %}{% endblock %}</title>
      </head>
     <body>
      <div id="content">
       {% block content %}{% endblock %}
      </div>
      <div id="footer">
       {% block footer %}{% endblock %}
      </div>
     </body>
     </html>

## Créer un thème enfant qui hérite de la base
Nous allons créer un thème enfant qui va hérité du template de base.
Nous allons utiliser le tag `{% extends "::base.html.twig" %}`

>Oh, ça ne vous rappelle rien ? Le mot clé extends comme en PHP!
 
Une fois que vous avez spécifié que ce template enfant hérite de la base, vous pouvez à présent intégrer les blocks que vous désirer **réécrire** (override).

Par exemple, vous pouvez avoir la même structuration de page pour tout votre site, mais certaines pages doivent charger une librairie Javascript spécifique, dans ce cas, vous devez réécrire le block correspondant.

## Charger dans des blocks spécifiques les fichiers de style et le javascript nécéssaire


## Manipuler les principales syntaxes
    {% for item in array %}

## Travailler avec les données envoyés par le contrôleur
dump

## Utilisation d'un macro Twig