# Dispatch des postes

Application web installable (iPhone et Android) pour organiser une équipe d'entrepôt :

- **Équipe** : fiche complète par personne — rôle (opérateur ou chef d'équipe), shift habituel, jours de repos, matricule, téléphone, type de contrat (CDI, CDD, intérim avec agence, alternance, stage), date d'entrée et de fin, ancienneté, postes maîtrisés, note. Alertes fins de contrat et arrivées, archivage des départs, export Excel de l'équipe.
- **Dates de contrat** appliquées partout : avant l'entrée et après la fin, la personne n'apparaît ni au planning, ni au dispatch, ni dans les présences.
- **Répartition des repos** : pour un mois donné, jours de repos fixes et consécutifs pour chacun, équilibrés par shift pour avoir le même nombre de présents chaque jour (aperçu avant d'appliquer, les autres mois ne changent pas).
- **Planning** : vue de la semaine ; une case touchée = changement ponctuel (autre shift, repos décalé, congé). Compteur d'opérateurs par shift et par jour.
- **Dispatch** : on choisit le jour et le shift, les personnes prévues sont cochées automatiquement. Le chef d'équipe est affiché en tête et dans le message WhatsApp, mais il encadre : il n'est jamais tiré au sort sur un poste.
- **Postes** Scanner 1/2, Trieur 1/2, Bipeur 1/2 (modifiables). À la pause, nouveau tirage au sort : chacun change de poste et personne ne garde le même poste dans la deuxième partie du shift (réserve comprise).
- **Tirage au sort** vraiment aléatoire, avec une règle : personne ne reprend un poste qu'il a tenu lors de son dernier jour de travail (règle « Pas 2 jours de suite », activable).
- **Présences** : pointage dans le Dispatch (présent, retard avec heure d'arrivée, absence avec motif : maladie, congé, injustifiée, autre). Bilan du mois par personne (présences, absences, retards, minutes), envoi WhatsApp et export tableau pour Excel.
- **Heures travaillées** par semaine et par mois pour chaque personne : prévues (planning), réalisées (pause et retards déduits, heure de départ pour les départs anticipés ou heures en plus), écart, heures en plus, congés, comparaison avec les heures du contrat ; détail jour par jour, envoi WhatsApp, export Excel.
- **EPI** : liste modifiable (chaussures, gilet, gants, casquette anti-heurt, bouchons d'oreilles, lunettes, cutter…), suivi par personne (reçu, date de remise, taille, rendu), alertes EPI manquants et EPI à récupérer.
- **Congés et absences** : demandes (congés payés, RTT, récupération, absence autorisée ou sans solde, maladie, formation), validation par le responsable du shift, alerte si l'effectif devient insuffisant, effet sur le planning, le dispatch et les heures payées, export Excel.
- **Journal des modifications** (Historique) : qui a fait quoi et quand — dispatch, pointage, planning, fiches, EPI, congés, réglages, accès. Filtre par shift, export Excel. Avec la base partagée, chaque chef d'équipe voit en direct les modifications des autres (pastille sur Historique, « Dernière modification par … » dans le Dispatch).
- **Shifts** réglables (horaires, pause), partage WhatsApp, historique, sauvegarde/restauration.

Les données restent sur le téléphone de chaque utilisateur (aucun serveur, aucune donnée dans ce dépôt). L'app fonctionne hors ligne une fois ouverte.

**Installer :** ouvrir https://ozanapremier225-creator.github.io/dispatch-postes/ puis « Sur l'écran d'accueil » (iPhone, Safari › Partager) ou « Installer l'application » (Android, Chrome › ⋮).

## Brancher la base partagée (une seule fois, par un administrateur)

Tout est guidé dans l'app : **Réglages › Accès et équipe partagée**.

1. Ouvrir https://console.firebase.google.com avec son compte Google › « Créer un projet » › nom `dispatch-postes`, Google Analytics désactivé.
2. Dans le projet, icône Web `</>` › surnom « Dispatch », sans Firebase Hosting › Enregistrer. Copier le bloc `firebaseConfig`.
3. Authentication › Commencer › Sign-in method › **Anonyme** › Activer.
4. Firestore › Créer une base de données › **Édition Standard** › identifiant `(default)` › emplacement **eur3 (Europe)** › **mode production**.
5. Dans l'app, « Copier les règles » (ou copier `firestore.rules`), puis Firestore › Règles › coller › **Publier**.
6. Coller le bloc `firebaseConfig` dans l'app › « Brancher la base partagée » › créer la base avec un code de site (tu deviens administrateur).

En cas de souci, l'app indique l'étape à refaire. Ensuite : « Inviter un collègue » envoie un lien qui branche son app sur la base (le code du site se donne à part). Sur iPhone, si l'app installée ne propose pas de rejoindre l'équipe, coller ce lien dans Réglages.

