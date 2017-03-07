# Notifications

NotificationController gère tout l'envoie des notifications en fonction de son type à l'user concerné.  

Les méthodes seront à appelées depuis différents controllers via Response::read("controller", "method", ...args);  

## Codes des notifications 

* *Nouvel abonnement* : **1**. L'utilisateur est notifié que quelqu'un veut s'abonner à son compte. SEULEMENT POUR LES PROFILS PRIVES.
* *Abonnement accepté* : **2**. L'utilisateur a accepté votre demande d'abonnement.
* *Nouvel abonné* : **3**. L'utilisateur a un nouvel abonné.
* *Nouveau like* : **4**. Tel post a reçu un like.
* *Nouveau commentaire* : **5**. Tel post à un nouveau commentaire
* *Nouveau like sur un commentaire* : **6**. Tel commentaire sur tel post à un nouveau like
* *Vous êtes admin* : **7**.
* *Vous êtes modérateur* : **8**.
* *Vous avez perdu vos droits* : **9**.
