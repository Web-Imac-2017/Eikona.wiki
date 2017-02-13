Afin de communiquer avec le front, les contrôleurs doivent renvoyer des réponses au format JSON, sur le même modèle qu'une API REST.
Dans un but d'unifier et de simplifier l'émission de ces réponses, une classe **Response** à été mise en place.

# Émission d'une réponse
Exemple d'émission d'une réponse de type "Succès" retournant un nom d'utilisateur:
```PHP
$response = new Response();
$response->setSuccess();
$response->bindValue("userName", "Utilisateur42");
$response->send();
```
Analyse ligne par ligne:  
* On commence par instance la classe **Response**.  
* On indique que la réponse est un succès.  
* On attache une variable "userName" contenant "Utilisateur42".  
* Enfin, on envoie la réponse.  

Afin d'alléger l'écriture, la classe **Response** support le chaining:
```PHP
$response = new Response();
$response->setSuccess()
         ->bindValue("userName", "Utilisateur42")
         ->send();
```

Cette requête prendra la forme suivante une fois transmise:
```JSON
{
  "status": "success",
  "message": "",
  "data": {
    "userName": "Utilisateur42"
  }
}
```

# Méthodes
## setSuccess([$msg])
Donne le statut "success" à la réponse.
Le message est optionnel, il permet juste de donner plus d'informations sur la réponse.

## setFailure([$msg])
Donne le statut "error" à la réponse.
Le message est optionnel, il à comme valeur par défaut : "An error occured. Please try again.".

## bindValue($vName, $value)
Attache une nouvelle variable à la réponse.
**$vName** est le nom à donner à la variable.
**$value** est la valeur de la variable. Celle-ci peut être un entier, une chaine de caractères, un tableau, etc.

## unlinkValue($vName)
Supprime une variable de la réponse.
**$vName** est le nom de la variable à supprimer.

## send()
Génère le code JSON et l'imprime à l'écran.
$send()$ va aussi définir le contenu de la page comme `application/json`