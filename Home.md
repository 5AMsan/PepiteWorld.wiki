## Welcome to the PepiteWorld wiki!

### Les images
Afin que les images contenus dans les sliders soient ajustées, leur taille minimum devra être de 580px de hauteur. 
une image trop large (sortant de la zone d'affichage) sera forcément rognée.

### FontSampler
Lorsque que l'on crée un FontSampler, ne pas oublier d'ajoute le texte 'Initial' dans les options (qui passent donc en "Custom"). Une fois le FontSampler créé, on peut ajouter ce champ via l'action "Edit set".
Sans cette valeur, la liste déroulante de sélection du FontSampler lors de l'édition d'une font restera vide.

Lorsqu'on ajoute une font, penser à remplir tous les champs pour les différentes option de la police :
 - Liens (x3)
 - Texte de support

### Ajouter un police pour le logo
Ajouter les fichiers de la typo dans le dossier `dist/fonts.
Elle doit s'appeler "Pepite-Logo#". Le fichier OTF fait foi.

Ensuite il faut ajouter la config de la font dans les css personnaliser : 
```
@font-face {
    font-family: 'pepite-logo-5';
    src: url('../fonts/Pepite-Logo5.eot');
    src: url('../fonts/Pepite-Logo5.woff2') format('woff2'), url('../fonts/Pepite-Logo5.woff') format('woff'), url('../fonts/Pepite-Logo5.otf') format('truetype');
    font-weight: normal;
    font-style: normal;
}

Attention : Indiquer l'adresse complète du lien : https://www.pepite.world/wp-content/themes/pepite-world/dist/fonts/...

```
Declarer toutes les variantes d'URL nécessaire à cet androit.

Le reste est gérer côté serveur.

### Catégorie des éditions

On les administre depuis la page d'options [ACF du groupe de champs](https://www.pepite.world/wp-admin/post.php?post=848&action=edit) en éditant le champ "Catégorie"