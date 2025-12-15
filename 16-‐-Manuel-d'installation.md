Comment   faire pour installer votre projet. (Pas un manuel d'utilisation !)

---
# Partie Physique

La partie physique est évidemment très compliquée à remettre en place par soi même sans connaitre le déroulement du projet et sans avoir la fontaine avec soi, et n'est probablement pas reproduisible sans avoir précisément le même matériel, voici une liste de ce qui est utilisé

Pour la partie physique, il faut:
- un raspberry pi 4 ou 5
- le code se trouvant dans le fichier Raspi
- un bouton
- une pompe
- une breadboard pour connecter les cables
- une alimentation

Le frontend et backend du fichier Raspi doivent tourner en même temps sur le raspi, pour cela, on peut lancer le fichier start_fontaine.sh qui est sensé lancer les deux côtés

Malheureusement, les chemins d'accès devaient être absolus, et ne correspondront probablement pas directement à l'arborescence de n'importe quel raspi, demandant peut-être de légères modifications des chemins absolus.

Un autre soucis est que la clé utilisée dans main.py pour faire des modifications sur Firebase est privée, et ne va bien entendu pas être partagée afin d'éviter l'accès à la DB par n'importe qui.

Il existe aussi un fichier clean_processes.sh pour arrêter toutes les instances du backend et du frontend si besoin

Le raspi utilisé a été renommé "jemlo" avec le code "jemlo134"

---