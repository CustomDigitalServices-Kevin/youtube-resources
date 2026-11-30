# Power Apps : l'IA remplit ta fiche à partir d'un mail et d'une image

Vidéo : https://youtu.be/dSEKdPUJHCo (en ligne le 3 décembre 2026 à 12:00, heure de Paris)

Fichiers de la démonstration, pour refaire l'essai dans ta propre application pilotée par modèle.

| Fichier | Usage dans la vidéo |
|---|---|
| `mail-de-livraison.txt` | Copie le texte, puis clique sur « Collage intelligent » dans la barre de l'assistant de formulaire. Chez moi, 5 champs remplis : Référence, Désignation, Détail, Quantité, Prix unitaire. |
| `fiche-produit-fournisseur-fictive.png` | Donne l'image avec « Chargement à la source ». Elle ajoute le carton de 12 pots, la conservation et la date limite (15/03/2027). |

Colonnes de ma table Produit placées sur le formulaire principal : Référence, Désignation, Détail, Quantité, Prix unitaire, Date DLC, DLC (Oui/Non) et Zone (recherche vers la table Zone). L'assistant n'a rempli ni DLC ni Zone : DLC affichait déjà Non avant le collage, et Zone est une colonne de recherche, type absent de la liste citée par la documentation.

Société, produit et prix inventés. Aucune donnée réelle.

Documentation Microsoft : https://learn.microsoft.com/power-apps/user/form-filling-assistance
