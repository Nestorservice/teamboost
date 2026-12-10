# TeamBoost

Prototype React pour organiser des membres par équipe et modifier le tableau visuellement. Le tableau démarre avec des exemples. On peut ajouter une équipe, enregistrer un membre, marquer un favori, retirer un membre et changer la couleur d’une équipe. L’état de cette version est conservé en mémoire pendant la session; le dépôt ne fournit pas de serveur de persistance.

## Démarrage local

```bash
git clone https://github.com/Nestorservice/teamboost.git
cd teamboost
npm install
npm start
```

Ouvrir l’adresse affichée dans le terminal. `npm run build` produit les fichiers statiques à déployer.

## Organisation

[`src/App.js`](src/App.js) possède l’état et les actions. Les formulaires, équipes et cartes de membres sont répartis dans [`src/components/`](src/components/).
