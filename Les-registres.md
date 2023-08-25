## Les registres de base de ARMv8-M



Par défaut ARMv8 Cortex M33 possède 16 registres de taille 32 bits. Il y a deux types de registres, les registres à usage général et les registres spéciaux.



Dans les registres à usage général, on trouve deux catégories :

* les registres bas (de r0 à r7), ce sont des registres tout usage disponibles pour toutes les instructions 16 et 32 bits.

* les registres hauts (de r8 à r12), ce sont des registres tout usage seulement disponibles pour les instructions 32 bits.



Ainsi que trois autres registres :

* r13 (SP), Stack Pointer, pointeur de pile indiquant l'adresse mémoire actuelle de la pile.

* r14 (LR), Link Register, ce registre est automatiquement mis à jour lors d'appel de fonction. Il va contenir l'adresse de retour de la fonction.

* r15 (PC), Program Counter, ce registre indique l'adresse de l'instruction à exécuter. On peut le modifier pour faire des sauts dans le code.





![Registre de base](https://github.com/Rezart034/TrustZone_ARMv8-M/blob/main/cm33-baseTRegister.png)



## Les registres spéciaux



Dans les registres spéciaux, on trouve tout d'abord le registre xPSR (Program Status Register), un registre d'état qui indique l'état d'exécution d'un programme. Il peut indiquer les valeurs de l'ALU (APSR), l'état d'exécution (EPSR) ainsi que le numéro de l'interruption en cours (IPSR).



L'APSR contient cinq drapeaux :

* (V) Overflow : indique si le résultat dépasse les valeurs permises.

* (C) Carry : indique s'il y a une retenue.

* (N) Negative : indique si le résultat est négatif.

* (Z) Zero : indique si le résultat est nul.

* (Q) Sticky Saturation : indique si le résultat a saturé.



L'EPSR indique si le microprocesseur exécute une instruction If-Then ou une instruction Load/Store Multiple Register. Cette information est utile, car ces instructions sont traitées spécialement dans le pipeline d'instruction quand une interruption survient.



L'IPSR quant à lui va contenir le numéro de l'interruption en cours.



![](https://ars.els-cdn.com/content/image/3-s2.0-B9780128032770000047-f04-04-9780128032770.jpg)



On a vu précédemment que le registre 13 est un pointeur de pile, ici, il sera un alias, car on utilise un pointeur différent selon le mode/état :

* PSP_NS : état **Non Secure** et mode **Thread**

* MSP_NS : état **Non Secure** et mode **Handler**

* PSP_S : état **Secure** et mode **Thread**

* MSP_S : état **Secure** et mode **Handler**

On utilise donc un pointeur de pile différent, mais celui-ci reste toujours accessible depuis le registre 13.



De plus chaque Stack Pointer à un pointeur Limit Register. On en a donc quatre :

* PSPLIM_NS : état **Non Secure** et mode **Thread**

* MSPLIM_NS : état **Non Secure** et mode **Handler**

* PSPLIM_S : état **Secure** et mode **Thread**

* MSPLIM_S : état **Secure** et mode **Handler**

Ce pointeur va permettre d'intercepter les débordements de pile (Overflow) avec une exception **UsageFault**. Cette exception correspond au bit STKOF=1 (STKOF = Stack Overflow) du registre UFSR.



Enfin, on a un registre CONTROL ainsi que trois registres de contrôle des exceptions/interruptions qui existent chacun en Secure et Non Secure.

On a donc :

* **PRIMASK** (registre de 1 bit) : utiliser pour masquer (désactiver) temporairement les interruptions dans le processeur. Lorsque le bit global d'interruption est activé dans le registre **PRIMASK**, cela signifie que les interruptions sont masquées, et le processeur ne répondra pas aux interruptions externes tant que ce masquage est actif.



* **FAULTMASK** : registre utilisé pour masquer les exceptions liées aux erreurs matérielles. Chaque bit dans le registre **FAULTMASK** correspond généralement à un type spécifique d'exception liée aux erreurs matérielles. En activant un bit, vous masquez l'exception correspondante, ce qui signifie que le processeur n'activera pas cette exception même si l'erreur matérielle se produit.



* **BASEPRI** : registre utilisé pour définir une priorité de base minimal pour les interruptions. Cela permet donc de bloquer donc toutes les interruptions ayant une priorité inférieure à celle définie dans ce registre. Les interruptions ayant une priorité égale ou supérieure seront toujours exécuté. Si l'on souhaite ne bloquer aucune interruption, on peut mettre le registre à 0.

![Registre spéciaux](https://github.com/Rezart034/TrustZone_ARMv8-M/blob/main/cm33-spe_register.png)

Il faut garder en tête que ces registres ont chacun deux occurrences, une **Secure** et une **Non Secure**.