Pour cet exemple, on utilisera la board lpcxpresso55s0.
Avant tout il est intéressant de noter qu'un projet **TrustZone** est composé de deux projets, un **Secure** et un **Non Secure**.


## Études des fichiers


On va ici s'attarder sur les fichiers ayant un lien avec l'utilisation du **TrustZone**.
 Tout d'abord on à les fichiers veneer_table.c et veneer_table.h qui vont contenir toutes les **Secure Entry Fonction**, soit les fonctions **Secure** pouvant être appelées depuis l'état **Non Secure**. Le fichier veneer_table.h ainsi que le fichier lpcxpresso55s06_hello_world_s_CMSE_lib.o vont être utilisés pour faire la connexion entre les deux projets. le fichier librairie est généré par le linker pendant la compilation du projet **Secure**, il faut donc toujours compiler le projet **Secure** en premier.

[Exemple de Secure Entry Fonction]

Enfin, on a deux fichiers, "tzm_config.c" et "tzm_config.h", qui ne sont utilisés que par le projet **Secure** et vont permettre de configurer l'environnement TrustZone.


## Définition des zones mémoires


Comme vu au-dessus, la définition des zones mémoires ce fait dans les fichiers "tzm_config.c" et "tzm_config.h". 


## Utilisation de l'IDE "MCUXpresso IDE"


Pour pouvoir mieux suivre le déroulement du programme, on utilise le **Debug Mode**. On pourra ainsi suivre chaque étape du programme que ce soit au niveau des registres, mais aussi du code (en C et en assembleur).

[Suite de screen des étapes à suivre pour lancer le Debug Mode]

On peut donc exécuter le projet **Secure** en mode **Debug** sur la board.

## Déroulement du programme


On remarque au lancement du programme que le registre msp à la même valeur que le registre msp_s (0x30007ff8). Cela nous confirme qu'au départ, on est en mode **Secure**.

[screen registre msp et msp_s au démarrage du programme]