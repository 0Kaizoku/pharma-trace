---
description: Démarrer tous les services ClinChain (Ganache, Backend, Frontend)
---

# Démarrage du projet ClinChain

Suivez ces étapes dans l'ordre pour lancer l'application complète.

## 1. Démarrer Ganache (Blockchain locale)

// turbo
```powershell
cd c:\Users\YAHIA\Desktop\Etudes\S9\projetblockchain\ClinChain
ganache-cli -p 7545 --networkId 5777 --account="0x2b427aa73ccd12456cd810d7c2c6b10378046426cfcb3261cb5d56862c900eb2,100000000000000000000" --account="0x048f0e26938df63a0f62bd8af7e2774481452fea9933d2c90bcfaa6cd76b844c,100000000000000000000" --account="0x984a813ef68808df5afda582a10b9bb936ccc861953b7954c39141fc622d1b69,100000000000000000000" --account="0xdeaa23e3ce408fb9180ed9c7dca3d8b5bb8504aaf19665d2fa94928c633805b7,100000000000000000000"
```

Attendre que Ganache affiche `Listening on 127.0.0.1:7545`.

## 2. Déployer le Smart Contract

// turbo
```powershell
cd c:\Users\YAHIA\Desktop\Etudes\S9\projetblockchain\ClinChain\Blockchaine
truffle migrate --reset
```

**Important :** Notez l'adresse du contrat `SupplyChain` affichée (format `0x...`).

Si l'adresse est différente de celle dans `application.properties`, mettez à jour le fichier :
`backend-blockchain\src\main\resources\application.properties`
Ligne : `blockchain.contract-address=0xNOUVELLE_ADRESSE`

## 3. Démarrer le Backend Spring Boot

// turbo
```powershell
cd c:\Users\YAHIA\Desktop\Etudes\S9\projetblockchain\ClinChain\backend-blockchain
mvn spring-boot:run
```

Attendre le message `Started BackendApplication` et les utilisateurs créés :
- grossiste/password
- hopitale/password
- pharmacien/password
- infirmier/password

## 4. Démarrer le Frontend Flutter

// turbo
```powershell
cd c:\Users\YAHIA\Desktop\Etudes\S9\projetblockchain\ClinChain\med_lot_manager
flutter run -d edge
```

Ou pour Chrome :
```powershell
flutter run -d chrome
```

## Résumé des URLs

| Service | URL |
|---------|-----|
| Backend API | http://localhost:8888/api |
| H2 Console | http://localhost:8888/api/h2-console |
| Frontend | Ouvert automatiquement par Flutter |
| Ganache RPC | http://127.0.0.1:7545 |

## Identifiants de connexion

| Utilisateur | Mot de passe | Rôle |
|-------------|--------------|------|
| grossiste | password | Créer des lots |
| hopitale | password | Valider les lots |
| pharmacien | password | Mettre en stock |
| infirmier | password | Administrer |
