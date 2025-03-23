Welcome to the projet-python wiki!
# Serveur 
- Création de la machine virtuelle Ubuntu server
- Création d'un utilisateur toto et son mot de passe toto
- Installation des mises à jour avec les commandes 
  - sudo apt update && sudo apt upgrade -y
- Installation et activation des services
  - sudo apt install openssh-server -y
  - sudo apt install apache2
  - sudo apt install mariadb-server
  - sudo apt install php
  - sudo apt install
- Création de la base de donnée avec MariaDB
- J'ai testé la connexion de la machine virtuelle avec l'utilisateur toto
  - ssh avec Mobaxterm -> OK
  - MariaDB avec Mysql Workbench -> OK
# Client
- Création du script en python
  - Se connecter avec l'adresse IP, nom d'utilisateur et le mot de passe
  - on arrive sur un menu on a 5 choix 
    - Liste
    - Ajouter
    - Modifier
    - Supprimer
    - Déconnecter