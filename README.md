# Garde Pharma

Trouver rapidement, de jour comme de nuit, la pharmacie de garde la plus proche et savoir si un médicament y est signalé disponible.

> Projet pratique en équipe. Niveau : accessible à intermédiaire.

## Le problème

La nuit, le dimanche ou un jour férié, trouver une pharmacie ouverte reste compliqué. La liste de garde circule par affiches, messages et bouche-à-oreille. Une fois sur place, le médicament peut manquer et il faut repartir ailleurs, parfois avec un malade à la maison.

## Qui utilise l'application

- **Le public**, sans compte : il cherche une pharmacie et un médicament.
- **Le gestionnaire de pharmacie** : il tient à jour sa fiche et ses disponibilités.
- **L'administrateur** : il saisit le calendrier des gardes et traite les signalements.

## Fonctionnalités à livrer

1. Afficher les pharmacies de garde du jour par ville, par quartier ou par proximité (géolocalisation).
2. Présenter une fiche par pharmacie : quartier, point de repère (« en face de… »), appel en un clic et itinéraire.
3. Saisir les périodes de garde et les importer depuis un fichier CSV, avec un rapport d'erreurs.
4. Permettre au pharmacien de déclarer un médicament disponible, avec la date de mise à jour affichée.
5. Garder la dernière liste consultable sans connexion (application web installable, ou PWA).
6. Laisser le public signaler une erreur : pharmacie fermée, numéro qui ne répond pas.

**Hors périmètre :** vente en ligne, envoi d'ordonnance, conseil médical, gestion complète du stock.

## Répartition en lots

L'équipe construit d'abord le frontend ensemble, puis le backend ensemble. Dans chaque phase, chacun travaille sur son lot. Les étapes détaillées sont dans le [plan de travail](docs/plan-de-travail.md).

| Lot | Backend | Frontend |
|---|---|---|
| **A. Pharmacies** | Modèle des pharmacies, coordonnées GPS, rôles et administration | Pages d'administration, fiche publique d'une pharmacie |
| **B. Calendrier de garde** | Périodes de garde, import CSV, contrôle des données | Écran de planning, envoi du fichier, affichage des erreurs d'import |
| **C. Recherche et proximité** | API « de garde aujourd'hui », calcul de distance, filtres | Page d'accueil, liste, carte (Leaflet et OpenStreetMap) |
| **D. Disponibilité** | Comptes des pharmaciens, déclarations de disponibilité, recherche par médicament | Espace pharmacien, recherche publique, date de mise à jour visible |
| **E. Hors ligne et signalements** | Signalements, file de modération, mise en cache côté serveur | Service worker, installation de la PWA, formulaire de signalement |

Règle de base : chacun garde le même lot dans les deux phases, et livre ainsi au moins une fonctionnalité complète, frontend et backend compris.

## Points de vigilance

- Une information périmée peut coûter cher à un malade : **toujours afficher la date de mise à jour** et inviter à appeler avant de se déplacer.
- La disponibilité reste indicative. L'application **ne donne aucun conseil médical** et **ne conserve aucune donnée de patient**.
- Travailler avec des **données fictives** (dossier [`donnees-exemple/`](donnees-exemple/)) tant qu'aucune source officielle n'est confirmée.

## Choix de la stack

_À décider en équipe en semaine 2, avec les raisons du choix._

| Couche | Choix | Pourquoi |
|---|---|---|
| Frontend | à définir | |
| Backend | à définir | |
| Base de données | PostgreSQL ou MySQL (avec migrations) | |
| Mise en ligne | à définir (Render, Vercel…) | |

## Lancer le projet

_À compléter dès que le squelette existe. Objectif : un nouveau venu lance le projet en moins de 15 minutes, avec des données d'exemple._

## Équipe

Voir le dossier [`equipe/`](equipe/). Pour contribuer, lire [CONTRIBUTING.md](CONTRIBUTING.md).

## Calendrier

| Semaine | Travail | Résultat attendu |
|---|---|---|
| 1 | Comptes GitHub, fiche de profil. Première pull request : sa présentation dans `equipe/prenom.md` | Chacun a fusionné une pull request |
| 2 | Entretiens sur le terrain, modèle de données, contrat d'API, choix de la stack, squelette du frontend | Issues créées, application vide qui démarre, tests lancés par GitHub Actions |
| 3 | Frontend de tous les lots, avec des données fictives. Entretiens individuels | Première démonstration sur téléphone |
| 4 | Squelette du backend, base de données, comptes et rôles, puis API de chaque lot | Premiers écrans branchés sur le serveur |
| 5 | Fin du backend et de l'intégration, tests, essai avec un vrai utilisateur, corrections | Liste des retours traités |
| 6 | Mise en ligne, documentation, démonstration finale, bilan | Application en ligne et README complet |
