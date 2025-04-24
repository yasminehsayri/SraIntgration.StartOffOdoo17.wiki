sequenceDiagram
    participant C as Candidat
    participant F as Frontend Odoo
    participant RH as Équipe RH
    participant INF as Responsable IT
    participant REC as Module Recrutement
    participant ON as Module Onboarding
    participant OFF as Module Offboarding
    participant DB as Base de Données

    %% Publication de l'offre
    RH->>F: Créer/Modifier Offre d'emploi
    F->>REC: POST /job_offers
    REC->>DB: Sauvegarde de l'offre
    DB-->>REC: Offre créée
    REC-->>F: Offre publiée

    %% Candidat postule
    C->>F: Soumettre CV
    F->>REC: POST /applications
    REC->>DB: Sauvegarde du CV
    DB-->>REC: ID CV
    REC-->>F: Accusé de réception

    %% Analyse automatique du CV
    REC->>REC: Analyse automatique ATS
    REC-->>RH: Score de candidature

    %% Authentification
    INF->>F: Accès sécurisé selon rôles
    F-->>INF: Authentification réussie

    %% Pré-sélection & traitement RH
    RH->>F: Voir CV pré-sélectionnés
    F->>REC: GET /applications?score>threshold
    REC->>DB: Récupérer CV pertinents
    DB-->>REC: Résultats
    REC-->>F: Liste CV pertinents

    %% Planification d’entretien
    RH->>F: Planifier entretien
    F->>REC: POST /interviews
    REC->>DB: Enregistrer planning
    DB-->>REC: Confirmé
    REC-->>F: Entretien planifié

    %% Génération automatique du contrat
    RH->>F: Valider candidat retenu
    F->>REC: POST /create_employee_profile
    REC->>DB: Créer profil employé
    DB-->>REC: Employé créé
    REC-->>F: Contrat généré automatiquement

    %% Planification onboarding
    RH->>F: Planifier onboarding
    F->>ON: POST /onboarding/plan
    ON->>DB: Tâches onboarding sauvegardées
    DB-->>ON: OK
    ON-->>F: Planning établi

    %% Création de compte utilisateur
    INF->>F: Créer compte + droits
    F->>ON: POST /access/create
    ON->>DB: Enregistrer accès
    DB-->>ON: Accès confirmés
    ON-->>F: Accès fournis

    %% Gestion des formations
    RH->>F: Assigner formation
    F->>ON: POST /training/schedule
    ON->>DB: Formation planifiée
    DB-->>ON: Formation enregistrée
    ON-->>F: Formation ajoutée

    %% Offboarding
    RH->>F: Démarrer processus de sortie
    F->>OFF: POST /offboarding/start
    OFF->>DB: Marquer employé sortant
    DB-->>OFF: OK

    %% Récupération équipement
    RH->>F: Récupérer équipement
    F->>OFF: POST /equipment/return
    OFF->>DB: Mise à jour inventaire
    DB-->>OFF: OK

    %% Désactivation des accès
    INF->>F: Désactiver comptes
    F->>OFF: POST /access/revoke
    OFF->>DB: Suppression des droits
    DB-->>OFF: OK

    %% Entretien de départ
    RH->>F: Planifier entretien de départ
    F->>OFF: POST /exit-interview
    OFF->>DB: Enregistrer entretien
    DB-->>OFF: OK
    OFF-->>F: Processus de sortie terminé
