# Stock & Caisse

Application de gestion de stock et de caisse avec un compte privé par personne. Firebase Authentication gère les comptes, la vérification d’adresse e-mail et la récupération du mot de passe. Cloud Firestore synchronise les produits, ventes et paramètres de chaque compte.

## Configuration et publication

Suis le guide [DEPLOY_FIREBASE.md](DEPLOY_FIREBASE.md) pour créer un projet Firebase, raccorder GitHub Actions et obtenir l’URL partageable Firebase Hosting.

La configuration web de Firebase se trouve dans `firebase-config.js`. Ces valeurs sont destinées au navigateur; les règles Firestore protègent les données en limitant chaque compte à son propre document.

Pour un aperçu local, configure Firebase puis lance `run.bat` et ouvre http://localhost:8000.
