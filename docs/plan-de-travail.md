# Plan de travail

Comme décidé ensemble, on fait d'abord tout le frontend, puis tout le backend. Chacun prend un lot (A à E, voir le [README](../README.md)) et le garde jusqu'à la fin. Vous aurez donc tous touché aux deux côtés, et on évite de modifier les mêmes fichiers en même temps.

Si une étape prend plus de temps que prévu, on en parle au point de la semaine et j'ajuste ce document.

## À retenir avant de coder

Pendant la phase frontend, le serveur n'existera pas encore. Pour ne pas devoir refaire les écrans après, je vous demande trois choses :

1. On écrit le contrat d'API avant les écrans, dans `docs/api/openapi.yaml`. C'est la liste des adresses que le frontend va appeler, avec les données qu'il reçoit.
2. En attendant le serveur, les écrans utilisent de fausses réponses en JSON, qui respectent ce contrat.
3. Les écrans passent toujours par un même dossier de fonctions pour lire les données (par exemple `getPharmaciesDeGarde()`). Le jour où le serveur est prêt, on change ces fonctions et pas les écrans.

S'il manque une donnée dans le contrat, n'inventez pas un champ dans votre coin : proposez la modification dans une pull request et on en discute.

## Semaine 1 : on s'installe

Le premier jour, chacun :

- [ ] accepte l'invitation à l'organisation GitHub (elle arrive par e-mail) ;
- [ ] installe Git et VS Code, puis clone le dépôt ;
- [ ] lit le [README](../README.md) et [CONTRIBUTING.md](../CONTRIBUTING.md) ;
- [ ] crée une issue « Ajouter la fiche de Prénom », se l'attribue et note son numéro ;
- [ ] crée sa branche avec ce numéro (par exemple `feature/12-fiche-aminata`), copie `equipe/_modele.md` en `equipe/prenom.md` et le remplit ;
- [ ] ouvre sa pull request et relit celle d'un camarade.

Le dépôt est public : pas de numéro de téléphone ni d'adresse dans votre fiche.

D'ici la fin de la semaine, on répartit les lots et on prépare les questions à poser aux pharmaciens. Je considère la semaine réussie si chacun a fusionné une pull request.

## Semaine 2 : on prépare ensemble

Pas encore d'écrans cette semaine. On se met d'accord sur ce qu'on construit :

- [ ] interroger des pharmaciens et des habitants, et noter les réponses dans `docs/terrain.md` ;
- [ ] dessiner les écrans, sur papier si vous préférez, en pensant d'abord au téléphone ;
- [ ] décrire les données dans `docs/modele-donnees.md` : pharmacie, garde, médicament, disponibilité, signalement, utilisateur ;
- [ ] écrire le contrat d'API ;
- [ ] choisir la stack et remplir le tableau du README, avec nos raisons ;
- [ ] créer le squelette du frontend : navigation, styles communs, fausses données et un premier test lancé par GitHub.

Une ou deux personnes font le squelette en partageant leur écran, les autres suivent. On attend qu'il soit fusionné pour commencer les écrans. Pour le vérifier, quelqu'un qui ne l'a pas écrit doit réussir à lancer le projet en moins de 15 minutes avec le README.

## Semaine 3 : le frontend

| Lot | Écrans |
|---|---|
| A. Pharmacies | Fiche publique (quartier, point de repère, appel en un clic, itinéraire), formulaires d'administration |
| B. Calendrier de garde | Planning, envoi du fichier CSV, affichage des erreurs d'import |
| C. Recherche et proximité | Accueil, liste des pharmacies de garde, filtres par ville et quartier, carte |
| D. Disponibilité | Connexion, espace pharmacien, recherche d'un médicament |
| E. Hors ligne et signalements | Formulaire de signalement, liste pour l'administrateur, installation de la PWA, dernière liste consultable sans connexion |

Pour chaque écran, pensez aussi à ce qu'on voit pendant le chargement, quand il n'y a aucun résultat et quand ça échoue.

En fin de semaine, on parcourt toute l'application sur un téléphone et on la montre à quelqu'un d'extérieur au groupe. C'est aussi la semaine des premiers entretiens individuels.

## Semaines 4 et 5 : le backend

On commence ensemble par ce dont tout le monde a besoin : le squelette du serveur, la base de données avec ses migrations, les données d'exemple, puis les comptes et les rôles. Ensuite, chacun reprend son lot :

| Lot | Côté serveur |
|---|---|
| A. Pharmacies | Enregistrement des pharmacies et de leurs coordonnées GPS, droits d'administration |
| B. Calendrier de garde | Périodes de garde, import CSV, contrôle de chaque ligne et rapport d'erreurs |
| C. Recherche et proximité | Pharmacies de garde aujourd'hui, filtres, calcul de distance |
| D. Disponibilité | Comptes des pharmaciens, déclarations de disponibilité, recherche par médicament |
| E. Hors ligne et signalements | Réception des signalements, modération, mise en cache |

Branchez vos écrans dès que votre API répond, n'attendez pas la fin de la semaine 5. À la fin de cette phase, les fausses données ne servent plus qu'aux tests, et on fait essayer l'application à un vrai utilisateur.

## Semaine 6 : on termine

On n'ajoute plus de fonctionnalité. On corrige les retours, on met l'application en ligne, on complète le README et on prépare la démonstration. Chacun y présente une partie qu'il a écrite. On garde aussi un moment pour le bilan et les seconds entretiens individuels.

## Au quotidien

On se voit 30 minutes par semaine : ce qui est fait, ce qui bloque, ce qui suit, et une petite démonstration.

Si vous êtes bloqué depuis plus d'une heure, écrivez dans l'issue ce que vous avez essayé et demandez de l'aide. Ce n'est pas un problème d'être bloqué, c'en est un de le rester trois jours sans rien dire.
