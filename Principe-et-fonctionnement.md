# Principe et fonctionnement
La séparation entre les deux modes ce fait par définition mémoire. Deux nouvelles fonctionnalitées:
* **La Secure Attribution Unit** (SAU) :
* **L'implementation Defined Attribution Unit** (IDAU) : 

Une nouvelle exception à été créé : **SecureFault** (exception 7). 
Cette exception à lieu quand il y a une tentative d'accès à la zone **Secure** depuis l'état **Non Secure** sans passer par l'instruction **Secure Gateway**.
