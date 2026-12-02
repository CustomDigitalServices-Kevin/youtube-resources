# Copilot Studio : créer une rubrique qui calcule un devis

Vidéo : https://youtu.be/QCdjnX7Hxss (en ligne le 8 décembre 2026 à 18:00, heure de Paris)

Tout ce que je tape dans la vidéo, pour refaire la rubrique « Estimer un devis » dans ton propre agent standard.

| Fichier | Usage dans la vidéo |
|---|---|
| `textes-a-copier.txt` | Les textes saisis, dans l'ordre des étapes : nom de l'agent, description de la rubrique, questions, options, variables, les 2 formules, la condition, les 3 messages et les phrases de test. |

## Les 2 formules

Formule du prix (nœud « Définir la valeur de la variable », variable `Prix`, « Valeur de fin » puis les 3 points, onglet « Formule ») :

```
Switch(Text(Topic.Produit), "Flyers A5", 0.15, "Cartes de visite", 0.08, "Affiches A3", 1.5) * Topic.Quantite
```

Formule de la remise (2e nœud « Définir la valeur de la variable » sous la condition, même variable `Prix`) :

```
Topic.Prix * 0.9
```

Les 2 formules s'écrivent avec un point pour les décimales et des virgules entre les valeurs, même dans l'interface en français. Le panneau « Entrer une formule » affiche « Type : Decimal » et une coche verte sous « Sortie ».

## Ce qu'il faut régler à la main

- Agent : « Nouvel assistant », petite flèche, 3e entrée « Assistant » avec le badge « Standard ».
- 1re question : « Identifier » sur « Options à choix multiples », variable `Produit`. Copilot Studio ajoute seul une « Condition » par option : supprime les 3 conditions et la branche « Toutes les autres conditions ».
- 2e question : « Identifier » sur « Nombre », variable `Quantite` (sans accent), type number.
- Condition : `Quantite`, « est supérieur ou égal à », `1000`.

## Les 8 essais de la vidéo

Prix HT : Flyers A5 0,15 €, Cartes de visite 0,08 €, Affiches A3 1,50 €. Remise de 10 % à partir de 1000 exemplaires.

| Produit | Quantité | Calcul | Réponse de la rubrique |
|---|---|---|---|
| Flyers A5 | 500 | 500 x 0,15 | 75 € HT |
| Flyers A5 | 1000 | 1000 x 0,15 x 0,9 | 135 € HT |
| Cartes de visite | 250 | 250 x 0,08 | 20 € HT |
| Cartes de visite | 2000 | 2000 x 0,08 x 0,9 | 144 € HT |
| Affiches A3 | 40 | 40 x 1,50 | 60 € HT |
| Affiches A3 | 1000 | 1000 x 1,50 x 0,9 | 1350 € HT |
| Affiches A3 | 999 | 999 x 1,50 | 1498.5 € HT (affiché avec un point) |
| Cartes de visite | 1 000 (avec un espace) | 1000 x 0,08 x 0,9 | 72 € HT |

L'imprimerie, les produits et les prix sont inventés pour l'exemple.

## Documentation Microsoft

- Déclencheurs de rubrique : https://learn.microsoft.com/microsoft-copilot-studio/authoring-triggers
- Orchestration et descriptions : https://learn.microsoft.com/microsoft-copilot-studio/advanced-generative-actions
- Volet de test et crédits Copilot : https://learn.microsoft.com/microsoft-copilot-studio/faq-billing-licensing
