[README.md](https://github.com/user-attachments/files/25728203/README.md)
# 🍽️ Cantine Corner · Analyse Bancaire

Application d'analyse bancaire pour restaurateurs. Upload ton relevé bancaire (Excel/CSV) et visualise tes dépenses par catégorie, fournisseur, et obtiens des recommandations d'optimisation.

## Fonctionnalités

- 📊 Dashboard avec graphiques (camembert, barres, évolution mensuelle)
- 📋 Tableau de transactions avec tri, recherche et filtres
- 🏷️ Catégorisation automatique des fournisseurs (Food, Salaire, Charges Fixes, Charges Variables, Autres)
- ✏️ Correction manuelle des catégories
- ➕ Ajout de catégories personnalisées
- 💡 Recommandations d'optimisation avec ratios clés restauration

## Déploiement sur Netlify

### Méthode 1 : Via GitHub (recommandé)

1. Crée un nouveau repo sur GitHub
2. Push ce projet :
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/TON_USER/cantine-corner-analyse.git
   git push -u origin main
   ```
3. Va sur [app.netlify.com](https://app.netlify.com)
4. Clique **"Add new site"** → **"Import an existing project"**
5. Connecte ton repo GitHub
6. Les paramètres de build sont déjà configurés dans `netlify.toml`
7. Clique **"Deploy site"**

### Développement local

```bash
npm install
npm start
```

L'app sera accessible sur http://localhost:3000

## Catégories par défaut

| Catégorie | Exemples de fournisseurs |
|-----------|--------------------------|
| Food | Passion Froid, Metro, Auchan, Carrefour, Promocash... |
| Salaire | URSSAF, Pôle Emploi, Mutuelle, AG2R... |
| Charges Fixes | EDF, Loyer, Assurance, Impôts, Banque... |
| Charges Variables | DPS, Notez-Nous, Uber Eats, Deliveroo, Amazon... |
| Autres | Non catégorisé (à corriger manuellement) |
