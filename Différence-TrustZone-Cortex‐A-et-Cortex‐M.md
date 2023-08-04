# Différence TrustZone Cortex-A et Cortex-M

L'idée des deux restes la même, avoir deux zones distinctes, une Secure et une Non Secure.

La différence principale ce trouve dans le fonctionnement.

### TrustZone Cortex-A :
Utilisation du "Secure Monitor" comme entité pour gérer les transitions entre les deux états. A chaque changement on passe par une exception pour transférer le contrôle au "Secure Monitor". 

### TrustZone Cortex-M :
Pas d'utilisation du "Secure Monitor mais un changement d'état basé sur la zone mémoire. On défini des zones Secure et Non Secure à l'aide de deux outils :
* Secure Attribution Unit (SAU) : elle permet de définir des zones mémoires 
* Implementation Defined Attribution Unit (IDAU) : 

Ce choix permet au processeur Cortex-M utilisant la TrustZone d'avoir une transition avec une latence faible. 