## Créer un dossier de projet
    sudo mkdir workshop_twig

## Cloner le repo
    cd workshop_twig
    git init

Permet de ne pas oublier d'initialiser votre projet local avec un dossier .git


## php bin/composer install
Installation de toutes les dépendances de Symfony pour le projet et le paquet fixtures (déjà présent dans le composer.json)

Lien vers la doc : https://packagist.org/packages/doctrine/doctrine-fixtures-bundle

## Créer une base de donnée vierge sur PhpMyAdmin (votre local)
## Créer la structure de votre base de donnée depuis Doctrine
    php bin/composer schema:update --force
## Insérer les données présentes (mocks) dans votre base de données via fixtures-bundle 
    php bin/console doctrine:fixtures:load
