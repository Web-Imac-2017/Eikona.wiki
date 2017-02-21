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
  "code": 200,
  "status": "success",
  "message": "",
  "data": {
    "userName": "Utilisateur42"
  }
}
```

# Méthodes
## setSuccess([$code, [$msg]])
Donne le statut "success" à la réponse.
**$code** est le code HTTP de la réponse. 200 *OK* par défaut.
**$msg** est un message à attacher à la réponse, il permet juste de donner plus d'informations sur la réponse. Vide par défaut.

## setFailure([$code, [$msg]])
Donne le statut "error" à la réponse.
**$code** est le code HTTP de la réponse. 404 *Not Found* par défaut.
**$msg** est un message à attacher à la réponse, il permet juste de donner plus d'informations sur la réponse. Valeur par défaut : "An error occured. Please try again.".

## setCode($code)
Code HTML à donner à la requête.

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

# Codes HTML
[Liste exhaustive des codes HTTP](http://www.restapitutorial.com/httpstatuscodes.html)  

**Codes courants**:
```
100: 'Continue'
101: 'Switching Protocols'
200: 'OK'
201: 'Created'
202: 'Accepted'
203: 'Non-Authoritative Information'
204: 'No Content'
205: 'Reset Content'
206: 'Partial Content'
300: 'Multiple Choices'
301: 'Moved Permanently'
302: 'Moved Temporarily'
303: 'See Other'
304: 'Not Modified'
305: 'Use Proxy'
400: 'Bad Request'
401: 'Unauthorized'
402: 'Payment Required'
403: 'Forbidden'
404: 'Not Found'
405: 'Method Not Allowed'
406: 'Not Acceptable'
407: 'Proxy Authentication Required'
408: 'Request Time-out'
409: 'Conflict'
410: 'Gone'
411: 'Length Required'
412: 'Precondition Failed'
413: 'Request Entity Too Large'
414: 'Request-URI Too Large'
415: 'Unsupported Media Type'
500: 'Internal Server Error'
501: 'Not Implemented'
502: 'Bad Gateway'
503: 'Service Unavailable'
504: 'Gateway Time-out'
505: 'HTTP Version not supported'
```