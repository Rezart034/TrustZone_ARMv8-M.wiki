# Différence TrustZone Cortex-A et Cortex-M

### Cortex-A
Ils sont destinés à des applications plus puissantes et polyvalentes, tels que les smartphones, tablettes, serveurs, ordinateurs portables et autres dispositifs nécessitant des performances élevées. L'architecture ARMv8-A apporte des améliorations significatives par rapport aux générations précédentes, notamment la prise en charge de l'exécution en mode 64 bits. 

### TrustZone Cortex-A 
Utilisation du "Secure Monitor" comme entité pour gérer les transitions entre les deux états. A chaque changement on passe par une exception pour transférer le contrôle au "Secure Monitor". 

### TrustZone Cortex-M 
Pas d'utilisation du "Secure Monitor mais un changement d'état basé sur la zone mémoire. On défini des zones Secure et Non Secure à l'aide de deux outils :
* Secure Attribution Unit (SAU) : elle permet de définir des zones mémoires 
* Implementation Defined Attribution Unit (IDAU) : 

Ce choix de ce passer du "Secure Monitor" permet au processeur Cortex-M utilisant la TrustZone d'avoir une faible latence à chaque transition. 