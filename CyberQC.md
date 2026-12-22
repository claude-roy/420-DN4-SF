# Utilisation du site CyberQuébec

Voici les informations pour l’utilisation de l’environnement de CyberQuébec.

## Connexion au portail authentik

Pour vous connecter au portail d’authentification de CyberQuébec (authentik), rendez-vous à l’adresse [https://authentik2.cyberquebec.org](https://authentik2.cyberquebec.org) et entrez vos informations de connexion reçues par courriel.

## Accès à la documentation

Une fois connecté au portail, vous aurez accès à Cyberdrill pour gérer les informations de votre compte, à la documentation du site et à OpenNebula pour l’accès à vos VM.

Cliquez sur *Documentation*.

![Documentation de CyberQuébec.](images/CyberQCDocs.png "Figure 1 : Documentation de CyberQuébec.")

Une fois la page de documentation ouverte, cliquez sur *Guide de l’étudiant* (ce lien apparaît sur deux pages successives).  

Vous avez l’information sur la façon de modifier votre mot de passe et d’accéder au laboratoire. Cliquez sur *Accéder au laboratoire*. Vous devez lire l’information présentée.  

## Accès aux machines virtuelles avec OpenNebula

En suivant les informations de la documentation, ouvrez la page d’OpenNebula pour accéder à vos VM.

Je vous conseille de suivre les informations pour accéder à vos VM par la section *Services*. Si vous avez plus d’un service à votre nom, il est plus facile d’identifier quelle VM est dans quel service.  

Les VM sont associées à des services. Toutes les VM qui ont le même numéro de service se retrouvent regroupées dans le même réseau.  

## Informations sur les VM

Je vous rappelle que les identifiants des machines virtuelles sont :  

- Nom d’utilisateur : `env-admin`.  
- Mot de passe : `admin-env`.

## Instantanés (*snapshots*)

Accédez à votre service.  

![Accès au service.](images/CyberQCServices.png "Figure 2 : Accès au service.")

Une fois que la page de votre service est ouverte, cliquez sur *Rôles* pour afficher vos VM.  

![Affichage des VM.](images/CyberQCVMs.png "Figure 3 : Affichage des VM.")

Pour ouvrir la page de la VM, cliquez sur la VM à gauche, puis sur la VM dans la partie droite de la page.

![Accès à la VM.](images/CyberQCAccesVM.png "Figure 4 : Accès à la VM.")

Pour accéder aux instantanés, cliquez sur *Instantané*.  

![Accès aux instantanés.](images/CyberQCInstantanes.png "Figure 5 : Accès aux instantanés.")

Finalement, cliquez sur *Créer snapshot* et donnez un nom à votre instantané.  

![Prendre un instantané.](images/CyberQCCreerInstantane.png "Figure 6 : Prendre un instantané.")

Pour revenir à un instantané, cliquez sur les trois petits points à droite de l’instantané et choisissez *Revenir snapshot*.  

![Revenir à un instantané.](images/CyberQCRevert.png "Figure 7 : Revenir à un instantané.")

## Gestion de l’état d’une VM

Utilisez le menu déroulant *Machine Virtuelle (VM) state* pour gérer l’état d’une VM.  

Si un avertissement (*Warning*) s’affiche à côté d’une VM, elle est probablement arrêtée (*poweroff*).  

Pour relancer une VM arrêtée (*poweron*), choisissez *Resume*.  

![Lancer une VM.](images/CyberQCResume.png "Figure 8 : Lancer une VM.")

---

*Version 2026-12-22*
