Pour l'authentification, à savoir inscription, activation et connexion, des champs vont être remplis par l'utilisateur. Les contrôleurs vont utiliser les valeurs transmises afin de retourner une réponse qui indiquera si la requête est valide ou non. 
***
Il faudra que les **champs input des vues** respectent des conventions définies ci-dessous. 
# **Conventions**
La valeur de l'attribut **name** des champs input présents dans les formulaire a exactement **la même valeur que le nom du champ correspondant dans la base de données.**  
  
Par ex :
```html 
<input type="email" name="user_email" placeholder="Email" required>
```
va récupérer l'email de l'utilisateur et le renvoyer au contrôleur.  
  
La liste des différentes **name** selon les actions des utilisateurs est définie ci-dessous en détail
## ::register()
Enregistre un nouvel utilisateur dans la base de données (compte non activé)
### Input  
```html
<input type="text" name="user_name" required>  
<input type="email" name="user_email" required>  
<input type="password" name="user_passwd" required>  
<input type="password" name="user_passwd_confirm" required>
```
### Response

## ::signIn()
Permet à un utilisateur de se connecter et d'avoir accès aux services d'un membre connecté.  
### Input  
```html
<input type="email" name="user_email" required>  
<input type="password" name="user_passwd" required>  
```  
### Response

## ::activate()
Permet à l'utilisateur d'activer son compte et de pouvoir ensuite se connecter.  
Un mail est envoyé à l'utilisateur qui pourra activer son compte directement depuis sa boîte mail. Cependant, les formulaires ne s'affichent pas sur tous les webmails. C'est pourquoi il faut un **formulaire caché - input de type hidden -** pour que l'user puisse activer son compte dans ce cas.
```html
<input type="hidden" name="user_id" required>  
<input type="hidden" name="user_key" required>  
```  
### Response


