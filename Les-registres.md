# Les registres de base de ARMv8-M

Par défaut ARMv8 Cortex M33 possède 16 registres de taille 32bits. Il y à deux types de registres, les registres à usage général et les registres spéciaux.

Dans les registres à usage général on trouve deux catégories : 
* les registres bas (de r0 à r7),ce sont des registres tout usage disponibles pour toutes les instructions 16 et 32 bits.
* les registres haut (de r8 à r12), ce sont des registres tout usage seulement disponibles pour les instructions 32bits.

Dans les registres spéciaux on retrouve : 
* r13 (SP), Stack Pointer, pointeur de pile indiquant l'adresse de la dernière données ajoutée à la pile.
* r14 (LR), Link Register, ce registre est automatiquement mis à jour lors d'appel de fonction. Il va contenir l'adresse de retour de la fonction.
* r15 (PC), Program Counter, ce registre indique l'adresse de l'instruction à exécuter. On peut le modifier pour faire des sauts dans le code.
* xPSR, Program Status Register, c'est un registre d'état qui indique donc l'état d'exécution d'un programme. Il peut indiquer les valeurs de l'ALU (APSR), l'état d'exécution (EPSR) ainsi que le numéro de l'interruption en cours (IPSR).

![Registre de base](https://photos.app.goo.gl/ZX6eJXdn6UAsYS5a7)

L'APSR contient cinq drapeaux : 
* (V) Overflow : indique si le résultat dépasse les valeurs permises.
* (C) Carry : indique si il y a une retenue.
* (N) Negative : indique si le résultat est négatif.
* (Z) Zero : indique si le résultat est nul.
* (Q) Sticky Saturation : indique si le résultat à saturé.

L'EPSR indique si le microprocesseur exécute une instruction If-Then ou une instruction Load/Store Multiple Register. Cette information est utile car ces instructions sont traitées spécialement dans le pipeline d'instruction quand une interruption survient.

L'IPSR quant à lui va contenir le numéro de l'interruption en cours.

[Image xPSR] 


# Les registres spéciaux apporté par l'extension TrustZone



