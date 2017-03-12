# Les paramètres

Les paramètres sont utilisés pour stocker des informations susceptible de changer avec le temps. 
Exemple : Le nombre de profils maximal par utilisateur.

## Lire un paramètre
```PHP
global $PARAMS;
$valeurDuParam = $PARAMS->NOM_DU_PARAM;
```

Si le paramètre demandé n'existe pas, la valeur retournée est `false`.

## Ajouter un paramètre
Dans un soucis de portabilité, l'ajout d'un paramètre se fait directement dans le code de **ParamModel**.
Il faut ajouter le nom et la valeur du paramètre à ajouter au tableau situé ligne 19.
``` PHP
$defaultsParams = ["USER_MAX_PROFILES" => 3];
```

## Modification d'un paramètre

Pour modifier la valeur d'un paramètre, merci de vous reporter à la section du même nom dans la doc front.