install 
xampp
composer :scoop install composer
        composer -v
symfony :scoop install symfony-cli
        symfony -v


1. Créer la base dans XAMPP / MySQL
Dans phpMyAdmin → New → Base : gestion_produits_db
2. Modifier le fichier .env
DATABASE_URL="mysql://root:@127.0.0.1:3306/gestion_produits_db"
3. Tester la connexion
php bin/console doctrine:database:create

4. Créer l’entité product et categorie 
php bin/console make:entity Produit

    Nom      	Type	    Longueur	Null ?
    name	    string	    255 	    no
    description	text	    -	         yes
    price	    float	    -	        no
    createdAt	datetime	  - 	    no
Dans category le meme etape de product
php bin/console make:user
    Nom de la classe	User
    Champs Email comme identifiant ?	yes
    Voulez-vous stocker password ?	yes
5. faire migration 
php bin/console make:migration
php bin/console doctrine:migrations:migrate
6. Créer le contrôleur Produit
php bin/console make:controller ProduitController
7. ouvrire xampp
8. run
     symfony server:start

