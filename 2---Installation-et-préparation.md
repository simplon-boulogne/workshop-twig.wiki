## Créer un dossier de projet
    sudo mkdir workshop_twig

## Cloner le repo
    cd workshop_twig
    git init
    git clone https://github.com/simplon-boulogne/workshop-twig.git

## Installation du projet
    php bin/composer install

Installation de toutes les dépendances de Symfony pour le projet et le paquet `fixtures` (déjà présent dans le composer.json et dans le kernel)

Lien vers la doc `fixtures` (permet de générer des données dans votre base de donnée déjà présentes dans le projet : https://packagist.org/packages/doctrine/doctrine-fixtures-bundle

## Créer une base de donnée vierge sur PhpMyAdmin (votre local)
Accèder à votre instance de PhpMyAdmin et créez une nouvelle base de données.

## Créer la structure de votre base de donnée depuis Doctrine
    php bin/console doctrine:schema:update --force

## Insérer les données présentes (mocks) dans votre base de données via `fixtures-bundle` 
    php bin/console doctrine:fixtures:load

Vous êtes à présent prêt pour démarrer :D