Pour cet exemple, on utilisera la board lpcxpresso55s0.
Avant tout, il est intéressant de noter qu'un projet **TrustZone** est composé de deux projets, un **Secure** et un **Non Secure**.
Les exemples vus ici proviennent tous de l'ide MCUXPRESSO. J'ai de plus suivi le projet https://mcuoneclipse.com/2019/04/27/trustzone-with-armv8-m-and-the-nxp-lpc55s69-evk/ de Erich Styger pour mieux comprendre l'IDE ainsi que le déroulement du programme.




## Études des fichiers




On va ici s'attarder sur les fichiers ayant un lien avec l'utilisation du **TrustZone**.
 Tout d'abord, on a les fichiers veneer_table.c et son fichier d'en-tête veneer_table.h qui vont contenir toutes les **Secure Entry Fonction**, soit les fonctions **Secure** pouvant être appelées depuis l'état **Non Secure**. Le fichier veneer_table.h ainsi que le fichier lpcxpresso55s06_hello_world_s_CMSE_lib.o vont être utilisés pour faire la connexion entre les deux projets. Le fichier library est généré par le linker pendant la compilation du projet **Secure**, il faut donc toujours compiler le projet **Secure** en premier.
Le fichier header veneer_table.h se trouve aussi dans le projet **Non Secure**.


![](https://github.com/Rezart034/TrustZone_ARMv8-M/blob/main/Capture%20d'%C3%A9cran%202023-08-25%20111619.png)


On peut voir que cette fonction possède l'attribut **TZM_IS_NOSECURE_ENTRY**, une macro extension de "__attribute__((cmse_nonsecure_entry))", permettant d'indiquer qu'une fonction doit être accessible et appelable depuis le contexte non sécurisé (non-secure) d'un environnement TrustZone. Cette fonction effectue dans un premier temps une vérification pour garantir que la chaîne de caractères **s** est correctement formatée puis ensuite qu'elle est bien stocké en mémoire **Non Secure**. Si c'est bien le cas, elle fera appel à la fonction **PRINTF** pour afficher la chaîne de caractère **s** dans la console. On verra ensuite pendant l'exécution de l'exemple cette étape en assembleur.


Enfin, on a deux fichiers, "tzm_config.c" et "tzm_config.h", qui ne sont utilisés que par le projet **Secure** et vont permettre de configurer l'environnement TrustZone.




## Initialisation du TrustZone




Comme vu au-dessus, la définition des zones mémoires ce fait dans les fichiers "tzm_config.c" et son fichier d'en-tête "tzm_config.h". On y trouve la fonction **BOARD_InitTrustZone()** qui va configurer l'environnement **TrustZone** qui sera appelé par la fonction **SystemInitHook()**. C'est une fonction prédéfinie par la bibliothèque ou le framework utilisé pour le développement, et qui est souvent définie dans des fichiers de démarrage fournis par le fabricant du microcontrôleur ou l'environnement de développement. Cette fonction sera toujours appelée au démarrage du système, et ceux avant l'exécution du code principal.


![](https://github.com/Rezart034/TrustZone_ARMv8-M/blob/main/Capture%20d'%C3%A9cran%202023-08-25%20193650.png)


On peut voir que dans cette fonction sont configurés :
* La SAU : pour sa configuration, on commence par la désactiver et configurer tous les accès comme Secure (SAU->CTRL = 0;). On va ensuite sélectionner un registre mémoire (SAU->RNR = 0;) et définir l'adresse de base de ce registre (SAU->RBAR = SAU_REGION_0_BASE & SAU_RBAR = SAU_REGION_0_BASE & SAU_RBAR_BADDR_Msk;). Ensuite, on peut définir l'adresse de fin ainsi que les permissions (SAU->RLAR = ...). Les autres régions (1 et 2) sont ensuite configurées de la même manière.
* L'AHB : L'Advanced High-Performance Bus, un bus système utilisé dans les architectures ARM pour connecter différents composants et modules d'un SoC.
* Les pins GPIO : AHB_SECURE_CTRL->SEC_GPIO_MASK0 et AHB_SECURE_CTRL->SEC_GPIO_MASK1 : configurations permettant de spécifier si les broches GPIO sont autorisées (1) ou interdites (0) en termes d'accès sécurisé.
* Les interruptions : NVIC->ITNS[0] et NVIC->ITNS[1] : Ces registres déterminent si les interruptions sont **Secure** (0) ou **Non Secure** (1).




## Utilisation de l'IDE "MCUXpresso IDE"




Pour pouvoir mieux suivre le déroulement du programme, on utilise le **Debug Mode**. On pourra ainsi suivre chaque étape du programme que ce soit au niveau des registres, mais aussi du code (en C et en assembleur).


Avant de commencer, on peut voir un ajout de paramètre sur les deux projets :


![](https://github.com/Rezart034/TrustZone_ARMv8-M/blob/main/parametre_s.png)


Dans le projet **Secure** on ajoute deux commandes "--cmse-implib" et "--out-implib=hello_world_s_CMSE_lib.o" permettant de générer le fichier objet contenant les adresses des fonctions NSE.


![](https://github.com/Rezart034/TrustZone_ARMv8-M/blob/main/parametre_ns.png)


Dans le projet **Non Secure** on fait le lien avec le fichier objet.


On peut ensuite build le projet **Secure** dans un premier temps, puis le **Non Secure** dans un second. L'ordre est important, car permet de faire le lien entre le projet **Non Secure** et les fonctions **Secure** accessible depuis ce dernier.


![](https://github.com/Rezart034/TrustZone_ARMv8-M/blob/main/clic_build.png)


On peut ensuite exécuter le code en **Debug mode** : 


![](https://github.com/Rezart034/TrustZone_ARMv8-M/blob/main/clic_debug.png)




## Déroulement du programme


On remarque au lancement du programme que le registre msp à la même valeur que le registre msp_s (0x30007ff8). Cela nous confirme qu'au départ, on est en mode **Secure**.


![](https://github.com/Rezart034/TrustZone_ARMv8-M/blob/main/registre_depart.png)


On continue jusqu'au premier **breakpoint**, avant le passage au mode **Non Secure** :


![](https://github.com/Rezart034/TrustZone_ARMv8-M/blob/main/resultat_premier_breakpoint.png)


On avance ensuite avec Step Into pour faire instruction par instruction, tout en sélectionnant le bouton "Instruction Stepping Mode" pour le faire depuis les instructions **assembleurs** (petit "i" bleu en haut à droite).


![](https://github.com/Rezart034/TrustZone_ARMv8-M/blob/main/selection_par_instruction_assembleur.png)


On s'arrête sur l'instruction TZM_JumpToNormalWorld(NON_SECURE_START), c'est elle qui initie le passage au mode **Non Secure **. La variable NON_SECURE_START fait référence à l'adresse mémoire de la mémoire flash **Non Secure** (0x00010000).


![](https://github.com/Rezart034/TrustZone_ARMv8-M/blob/main/appel_main_ns.png)


EN avançant dans cette fonction, on peut voir un appel à la fonction resetHandler_ns(), dans laquelle on écrase le contenu des registres r0, r1, r2 et r3 :


 ![](https://github.com/Rezart034/TrustZone_ARMv8-M/blob/main/assembleur_reset_depart.png)




En continuant, on remarque ensuite que les registres r7 à r12 sont eux aussi écrasés : 


![](https://github.com/Rezart034/TrustZone_ARMv8-M/blob/main/ecrasement_autre_registre.png)


On peut voir après le "nettoyage" que le contenu des registres r0-r12 est uniformisé : 


![](https://github.com/Rezart034/TrustZone_ARMv8-M/blob/main/registre_ecrase.png)


En avançant dans les instructions, on peut voir l'instruction **blxns** qui permet de passer au mode **Non Secure** : 


![](https://github.com/Rezart034/TrustZone_ARMv8-M/blob/main/blxns_commande.png)


On remarque que l'instruction indique que le contenu du registre R4 est utilisé comme adresse cible d'appel de fonction. L'adresse de retour sera sauvegardée dans le registre LR.


En regardant les registres, on remarque bien que le registre **msp** et * msp_ns ont la même valeur, no est donc en mode **Non Secure** : 


![](https://github.com/Rezart034/TrustZone_ARMv8-M/blob/main/msp_non_secure.png)


On peut avancer jusqu'au prochain **breakpoint** se trouvant dans le main Non Secure, PRINTF_NSE(). À partir de là, on peut refaire du Step InTo depuis les instructions assembleur, car pour pouvoir faire appel à la fonction printf() il faudra passer en mode **Secure**.


![](https://github.com/Rezart034/TrustZone_ARMv8-M/blob/main/main_non_secure.png)


On passe donc par la fonction DbgConsole_Printf_NSE, définie dans le fichier veneer_table.c. Comme vu précédemment cette fonction sert de point d'entrer au mode **Secure**. EN suivant les instructions en assembleur, on peut y voir l'instruction **sg** qui fait la transition au mode **Secure**.


![](https://github.com/Rezart034/TrustZone_ARMv8-M/blob/main/Capture%20d'%C3%A9cran%202023-08-28%20115529.png)

Depuis le mode **Secure**, on a maintenant accès à la fonction printf() permettant l'affichage du texte :


![](https://github.com/Rezart034/TrustZone_ARMv8-M/blob/main/fonction_printf.png)

Enfin on peut voir l'instruction **bxns** permettant le retour du mode **Secure** vers **Non Secure** :

![](https://github.com/Rezart034/TrustZone_ARMv8-M/blob/main/bxns.png)