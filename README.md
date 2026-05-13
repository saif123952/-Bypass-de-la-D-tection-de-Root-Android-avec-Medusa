# -Bypass-de-la-D-tection-de-Root-Android-avec-Medusa
Introduction

Dans ce laboratoire de sécurité mobile, nous avons mis en place un environnement d’analyse dynamique Android utilisant les outils Frida, ADB et Medusa.
L’objectif principal est de préparer un environnement capable d’effectuer des techniques de bypass de détection de root sur des applications Android afin d’étudier leur comportement durant l’analyse dynamique.

Installation de Frida et Frida-tools

Cette étape montre l’installation des outils Frida et Frida-tools à l’aide de Python et pip sous Windows PowerShell.
Les paquets nécessaires à l’instrumentation dynamique Android ont été téléchargés et installés avec succès.
Cette installation permet d’utiliser Frida pour injecter des scripts JavaScript dans les applications Android en cours d’exécution.
![](https://github.com/user-attachments/assets/1d003d5e-52fb-4695-82cb-adb0d5d84daa)


Vérification de Frida et connexion ADB

Dans cette capture, plusieurs vérifications importantes ont été réalisées :

Vérification de la version de Frida installée
Vérification du module Python Frida
Vérification du fonctionnement d’ADB
Détection de l’émulateur Android connecté

Le résultat emulator-5554 device confirme que l’émulateur Android est correctement connecté et prêt pour l’analyse dynamique.
![](https://github.com/user-attachments/assets/21649862-32ac-4bb7-b4c8-d6060b1fc6d5)


Installation de Medusa

Cette étape montre le clonage du dépôt GitHub de Medusa, un framework d’analyse dynamique Android basé sur Frida.
Ensuite, les dépendances Python nécessaires ont été installées via le fichier requirements.txt.

Cette étape prépare l’environnement de travail pour l’utilisation des modules de bypass et d’analyse proposés par Medusa.
![](https://github.com/user-attachments/assets/d93b2c54-1e66-45d2-bb26-4c2f146053d1)

Vérification du fonctionnement de Medusa

Dans cette capture, la commande :

python medusa.py --help

a été exécutée afin de vérifier le bon fonctionnement de Medusa.

Le résultat affiche :

Le chargement des modules
Le nombre total de modules disponibles
Les différentes options de la ligne de commande

Cela confirme que Medusa est correctement installé et opérationnel.
![](https://github.com/user-attachments/assets/d6c02288-627f-4913-8f7b-a07e35355237)

Vérification de l’appareil Android et de Frida

Cette étape montre :

La vérification de la connexion de l’émulateur Android avec adb devices
La tentative de vérification du processus frida-server

Le résultat confirme que l’émulateur Android est toujours connecté et accessible depuis l’environnement d’analyse.
![](https://github.com/user-attachments/assets/356f73ec-b90d-4ab0-a214-a7323f0631c9)

Conclusion

Ce laboratoire a permis de mettre en place avec succès un environnement complet d’analyse dynamique Android basé sur Frida et Medusa.
Les différentes étapes ont permis d’installer les outils nécessaires, de connecter un émulateur Android, et de préparer les mécanismes utilisés pour contourner les protections de détection de root.

Ce type d’environnement est essentiel dans le domaine de la cybersécurité mobile pour réaliser des tests de sécurité, du reverse engineering et des analyses comportementales avancées sur les applications Android.
