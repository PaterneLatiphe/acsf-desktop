# ACSF Desktop

ACSF Desktop est une application de bureau destinée au suivi des personnes accompagnées par **ACSF-AFRIQUE SARL**.

Elle fonctionne hors ligne. Les données sont conservées dans une base SQLite locale sur l'ordinateur ; l'application ne les envoie pas vers un serveur.

## Ce que permet l'application

- Gérer les dossiers et les informations des personnes accompagnées.
- Consulter les volets de suivi Éducation, Santé, Social et Spiritualité.
- Organiser les rendez-vous selon les règles de proposition et de validation de l'agence et du client.
- Consulter le catalogue des prestations.
- Produire des exports Excel : listes, carnets de suivi et rapports.

Les règles détaillées des rendez-vous, des offres et des rapports sont documentées dans les fichiers `REGLES-RDV.md`, `OFFRES.md` et `RAPPORTS.md`.

## Technologies

Electron, React, TypeScript et SQLite via sql.js.

## Prérequis

- Node.js 20 ou version ultérieure ;
- npm.

## Installation et lancement

```bash
npm install
npm run verify
npm run build
npm run electron
```

Pour le développement avec Vite :

```bash
npm run dev
```

## Stockage et exports

La base est enregistrée dans le répertoire `userData` d'Electron, sous le nom `acsf-db.bin`. Une copie de secours est également conservée.

Les exports sont produits au format `.xlsx`. Dans l'application Electron, une boîte de dialogue permet de choisir le nom et l'emplacement du fichier.

## Mots-clés

ACSF, suivi social, accompagnement, gestion de dossiers, application desktop, logiciel hors ligne, SQLite, case management, social support, offline desktop app, seguimiento social, acompanhamento social.