# 🚀 Guide de déploiement — QuizForge sur Azure

## Architecture

```
quizforge/
├── index.html                        ← Application principale (SPA)
├── staticwebapp.config.json          ← Configuration Azure SWA (routes, headers)
├── api/                              ← Azure Functions (optionnel, pour backend)
└── .github/workflows/
    └── azure-static-web-apps.yml    ← CI/CD automatique GitHub Actions
```

---

## Option 1 — Déploiement via le portail Azure (recommandé pour débuter)

### Étape 1 — Créer la ressource Azure Static Web Apps

1. Connectez-vous sur **https://portal.azure.com**
2. Cliquez **+ Créer une ressource**
3. Recherchez **"Static Web Apps"** → Cliquez **Créer**
4. Remplissez le formulaire :
   - **Abonnement** : choisissez votre abonnement
   - **Groupe de ressources** : créez-en un (`rg-quizforge-prod`)
   - **Nom** : `quizforge` (sera dans l'URL)
   - **Plan d'hébergement** : Free (gratuit, 100 Go/mois)
   - **Région** : `West Europe` (ou `France Central`)
   - **Source** : GitHub

### Étape 2 — Connecter GitHub

1. Cliquez **Se connecter avec GitHub** → Autorisez Azure
2. **Organisation** : votre compte GitHub
3. **Repository** : le repo contenant ce projet
4. **Branche** : `main`
5. Laissez les chemins par défaut (app_location: `/`)

### Étape 3 — Finaliser

1. Cliquez **Vérifier + créer** → **Créer**
2. Azure crée automatiquement le fichier `.github/workflows/azure-static-web-apps.yml`
3. GitHub Actions se déclenche → déploiement en ~2 minutes
4. URL disponible : `https://[nom-généré].azurestaticapps.net`

---

## Option 2 — Azure CLI (déploiement en ligne de commande)

```bash
# 1. Installer Azure CLI
# https://docs.microsoft.com/fr-fr/cli/azure/install-azure-cli

# 2. Se connecter
az login

# 3. Créer le groupe de ressources
az group create \
  --name rg-quizforge-prod \
  --location "westeurope"

# 4. Créer la Static Web App
az staticwebapp create \
  --name quizforge \
  --resource-group rg-quizforge-prod \
  --source https://github.com/VOTRE_USERNAME/VOTRE_REPO \
  --location "westeurope" \
  --branch main \
  --app-location "/" \
  --login-with-github

# 5. Récupérer l'URL
az staticwebapp show \
  --name quizforge \
  --resource-group rg-quizforge-prod \
  --query "defaultHostname" -o tsv
```

---

## Option 3 — SWA CLI (déploiement direct sans GitHub)

```bash
# 1. Installer SWA CLI
npm install -g @azure/static-web-apps-cli

# 2. Se connecter à Azure
az login

# 3. Déployer directement le dossier
swa deploy ./quiz-app \
  --app-name quizforge \
  --resource-group rg-quizforge-prod \
  --env production
```

---

## Domaine personnalisé (optionnel)

```bash
# Ajouter votre domaine personnalisé
az staticwebapp hostname set \
  --name quizforge \
  --resource-group rg-quizforge-prod \
  --hostname www.mondomaine.com
```

Puis configurez votre DNS :
- **CNAME** : `www` → `quizforge.azurestaticapps.net`
- Azure gère le certificat SSL automatiquement (Let's Encrypt)

---

## Variables d'environnement (si vous ajoutez un backend)

```bash
az staticwebapp appsettings set \
  --name quizforge \
  --resource-group rg-quizforge-prod \
  --setting-names \
    "DATABASE_URL=votre_connection_string" \
    "JWT_SECRET=votre_secret" \
    "ENVIRONMENT=production"
```

---

## Coûts Azure

| Plan | Prix | Bande passante | Taille |
|------|------|---------------|--------|
| **Free** | 0 €/mois | 100 Go | 0.25 Go |
| **Standard** | ~8 €/mois | 100 Go inclus | 0.5 Go |

→ Pour commencer, le plan **Free** est largement suffisant.

---

## Checklist de déploiement

- [ ] Repo GitHub créé avec le code
- [ ] Ressource Azure Static Web Apps créée
- [ ] GitHub connecté à Azure
- [ ] `AZURE_STATIC_WEB_APPS_API_TOKEN` dans les secrets GitHub
- [ ] Premier déploiement GitHub Actions réussi ✅
- [ ] URL testée dans le navigateur
- [ ] (Optionnel) Domaine personnalisé configuré
- [ ] (Optionnel) Variables d'environnement ajoutées

---

## Liens utiles

- Portail Azure : https://portal.azure.com
- Documentation SWA : https://docs.microsoft.com/fr-fr/azure/static-web-apps/
- SWA CLI : https://azure.github.io/static-web-apps-cli/
- Status Azure : https://status.azure.com
