# Comment contribuer

Tout le monde suit les mêmes règles, encadrant compris.

## Le parcours d'une tâche

1. **Une tâche, une issue.** Elle est décrite dans une issue, attribuée à une personne et suivie sur le tableau du projet.
2. **Une branche par tâche.** Nom : `feature/<numéro-issue>-<description-courte>`, par exemple `feature/12-fiche-pharmacie`. Personne ne travaille directement sur `main`.
3. **Une pull request courte.** Elle explique ce qui change et comment le tester, et renvoie à l'issue (`Closes #12`).
4. **Une relecture obligatoire.** Un autre membre de l'équipe relit et commente, et les vérifications automatiques doivent passer.
5. **La fusion.** Une fois la relecture approuvée, le code rejoint `main` et la tâche est terminée.

## Les commandes de base

```bash
# Première fois : récupérer le projet
git clone https://github.com/UCAODEVTEAMS/garde-pharma.git
cd garde-pharma

# Pour chaque tâche : partir d'un main à jour
git checkout main
git pull
git checkout -b feature/12-fiche-pharmacie

# Travailler, puis enregistrer
git add .
git commit -m "Ajoute la fiche publique d'une pharmacie"
git push -u origin feature/12-fiche-pharmacie
```

Ensuite, ouvrir la pull request sur GitHub (un bouton « Compare & pull request » apparaît).

## Règles

- **Aucun secret dans le dépôt** : mots de passe, clés d'API, fichiers `.env`. Utiliser un fichier `.env.exemple` sans valeurs réelles.
- **Données fictives uniquement** pendant le développement. Aucune donnée de patient, jamais.
- **Mots de passe hachés**, droits vérifiés côté serveur, données saisies contrôlées.
- **L'IA est autorisée**, à une condition : l'auteur d'une pull request doit pouvoir expliquer chaque ligne et la modifier sur demande, en séance.

## Le rythme

- Un point par semaine, de 30 minutes : ce qui est fait, ce qui bloque, ce qui suit, avec une courte démonstration.
- Un entretien individuel en semaines 3 et 6.
