# Dispatch des postes

Application web installable (iPhone et Android) pour organiser une équipe d'entrepôt :

- **Équipe** : chaque personne avec son rôle (opérateur ou chef d'équipe), son shift habituel (Matin, Après-midi, Nuit) et ses jours de repos de la semaine.
- **Répartition des repos** : pour un mois donné, jours de repos fixes et consécutifs pour chacun, équilibrés par shift pour avoir le même nombre de présents chaque jour (aperçu avant d'appliquer, les autres mois ne changent pas).
- **Planning** : vue de la semaine ; une case touchée = changement ponctuel (autre shift, repos décalé, congé). Compteur d'opérateurs par shift et par jour.
- **Dispatch** : on choisit le jour et le shift, les personnes prévues sont cochées automatiquement. Le chef d'équipe est affiché et peut aussi tenir un poste.
- **Postes** Scanner 1/2, Trieur 1/2, Bipeur 1/2 (modifiables). À la pause, nouveau tirage au sort : chacun change de poste et personne ne garde le même poste dans la deuxième partie du shift (réserve comprise).
- **Tirage au sort** vraiment aléatoire, avec une règle : personne ne reprend un poste qu'il a tenu lors de son dernier jour de travail (règle « Pas 2 jours de suite », activable).
- **Présences** : pointage dans le Dispatch (présent, retard avec heure d'arrivée, absence avec motif : maladie, congé, injustifiée, autre). Bilan du mois par personne (présences, absences, retards, minutes), envoi WhatsApp et export tableau pour Excel.
- **Shifts** réglables (horaires, pause), partage WhatsApp, historique, sauvegarde/restauration.

Les données restent sur le téléphone de chaque utilisateur (aucun serveur, aucune donnée dans ce dépôt). L'app fonctionne hors ligne une fois ouverte.

**Installer :** ouvrir https://ozanapremier225-creator.github.io/dispatch-postes/ puis « Sur l'écran d'accueil » (iPhone, Safari › Partager) ou « Installer l'application » (Android, Chrome › ⋮).
