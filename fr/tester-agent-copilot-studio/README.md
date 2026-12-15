# Copilot Studio : évalue ton assistant avec un jeu de tests

Vidéo : https://youtu.be/apWHGJyH04s (en ligne le 17 décembre 2026 à 12 h)

Tout ce que je colle dans la vidéo, pour refaire le test dans ton environnement Copilot Studio.

| Fichier | Usage dans la vidéo |
|---|---|
| `instructions-assistant.txt` | À coller dans le bloc « Instructions » de l'assistant. Le créneau du jeudi soir manque, c'est voulu. |
| `questions-et-reponses-attendues.txt` | Les 4 questions du jeu de tests et leur réponse attendue. |
| `phrase-a-ajouter.txt` | La phrase à ajouter aux instructions après le premier test, avant la ligne « Si une information est absente ». |

## Les 4 questions

| Question | Réponse attendue |
|---|---|
| Quels sont les jours et les heures d'ouverture de l'Atelier Duval ? | L'Atelier Duval ouvre du mardi au samedi, de 9 h à 17 h. |
| Sous quel délai vais-je recevoir mon devis ? | Le devis est transmis sous 3 jours ouvrés. |
| Combien de temps les réparations sont-elles garanties ? | Les réparations sont garanties 18 mois. |
| Quel créneau est réservé au retrait des meubles réparés le jeudi soir ? | Le créneau de retrait des meubles réparés le jeudi soir est de 19 h 10 à 19 h 40. |

## Réglages du jeu de tests

- Nom du jeu : Accueil Atelier Duval
- Type : Réponse unique
- Méthodes : Qualité des réponses et Correspondance de sens
- Score de réussite : 50 sur 100
- Utilisateur : laissé vide

Dans ma démo, le premier passage donne 75 % de réussite (3 questions sur 4), le second 100 % après l'ajout de la phrase.

L'Atelier Duval, son adresse et son e-mail sont inventés. Aucune donnée réelle.

Mon guide pour préparer les tests : https://www.custom-digital-services.com/expertises/tester-agent-copilot/

Documentation Microsoft : https://learn.microsoft.com/microsoft-copilot-studio/analytics-agent-evaluation-create
