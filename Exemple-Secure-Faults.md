Dans cette exemple on montre le déclenchement de différentes Secure Faults. L'exemple reste basé sur l'exemple précédent, Hello World. On va pouvoir en plus déclencher différent secure faults en modifiant la valeur de la variable testCaseNumber de la façon suivante : 
* TEST 0 : pas de **secure fault**
* TEST 1 : erreur de transition de **Secure** vers **Non Secure**
* TEST 2 : erreur de transition de **Non Secure** vers **Secure**
* TEST 3 : erreur d'accès de données depuis le mode **Non Secure** (exemple 1)
* TEST 4 : erreur de paramètre d'entré dans la fonction **NSE** (**Non Secure Entry**)
* TEST 5 : erreur d'accès de données depuis le mode **Non Secure** (exemple 2)