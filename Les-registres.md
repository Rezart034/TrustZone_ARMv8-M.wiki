# Les registres de base de ARMv8-M

Par défaut ARMv8 Cortex M33 possède 16 registres de taille 32bits. Il y à deux types de registres, les registres à usage général et les registres spéciaux.

Dans les registres à usage général on trouve deux catégories : 
* les registres bas (de r0 à r7),ce sont des registres tout usage disponibles pour toutes les instructions 16 et 32 bits.
* les registres haut (de r8 à r12), ce sont des registres tout usage seulement disponibles pour les instructions 32bits.

Dans les registres spéciaux on retrouve : 
* r13 (SP), Stack Pointer,
* r14 (LR), Link Register,
* r15 (PC), Program Counter,
* xPSR, 

