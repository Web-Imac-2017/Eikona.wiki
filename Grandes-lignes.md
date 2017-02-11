# Autoloader

L'autoloader permet de charger dynamiquement les classes utilisées.
Il va chercher les classes appelées dans les dossiers suivants:
* models/
* views/
* controllers/
* Library/

La methode **staticLoads()** permet de spécifier des fichiers à inclure en tout temps.

# Dénomination des fichiers
Les documents se doivent de respecter une dénomination précise.
Les fichiers doivent se nommer : **<Nomdel'élément><Suffixe>.php**

## Pour les models
Les models doivent toutes avoir le suffixe **Model**
```
    UsersModel.php
    class UsersModel { }
```

## Pour les vues
Les vues doivent toutes avoir le suffixe **View**
```
    UsersView.php
```

## Pour les contrôleurs
Les contrôleurs doivent toutes avoir le suffixe **Controller**
```
    UsersController.php
    class UsersController { }
```
