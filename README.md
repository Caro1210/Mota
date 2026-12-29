# Mota

Projet WordPress autour des photographies de Nathalie Mota. Le dépôt contient le site et son thème personnalisé.

## Structure

`app/public/` contient WordPress ; le thème se trouve dans `app/public/wp-content/themes/Mota/`. `app/sql/local.sql` est un export de base de données. `conf/` et `logs/` accompagnent l’environnement local.

## Mise en route

Prévoir un environnement PHP et MySQL compatible avec WordPress. Le thème indique WordPress 6.5.2 minimum. Pour une restauration locale, importer `app/sql/local.sql`, adapter la configuration de base et l’URL du site, puis activer le thème Mota dans WordPress.

Les extensions présentes comprennent Advanced Custom Fields, Custom Post Type UI, Contact Form 7 et reSmush.it. Le thème charge aussi Select2 depuis un CDN ; une connexion Internet est nécessaire pour cette ressource.
