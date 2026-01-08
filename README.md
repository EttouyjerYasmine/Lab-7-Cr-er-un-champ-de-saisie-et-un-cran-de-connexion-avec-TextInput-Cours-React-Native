# TP - Application React Native avec Expo

## 📱 Description du Projet

Cette application React Native démontre la création d'une interface utilisateur complète avec plusieurs composants réutilisables. L'application inclut un système de connexion, un écran d'accueil avec formulaire, ainsi qu'un en-tête et un pied de page personnalisés.

## ✨ Fonctionnalités

- **En-tête (AppHeader)** : Titre de l'application avec design personnalisé
- **Formulaire de connexion (LoginScreen)** : Champs email et mot de passe avec validation
- **Écran d'accueil (WelcomeScreen)** : Message de bienvenue avec champ de saisie pour le prénom
- **Pied de page (AppFooter)** : Informations de copyright et droits réservés
- **Design cohérent** : Palette de couleurs unifiée (#333333 / #EDEFEE)

## 🏗️ Structure des Fichiers

```
Lab7/
├── app/
│   └── (tabs)/
│       └── index.js              # Point d'entrée principal
└── components/
    └── ui/
        ├── AppHeader.js          # Composant d'en-tête
        ├── AppFooter.js          # Composant de pied de page
        ├── LoginScreen.js        # Écran de connexion
        └── WelcomeScreen.js      # Écran d'accueil avec formulaire
```

## 📦 Technologies Utilisées

- **React Native** : Framework pour applications mobiles
- **Expo** : Plateforme de développement React Native
- **React Navigation** : Navigation entre les écrans
- **React Hooks** : Gestion d'état avec useState

## 🚀 Installation et Exécution

### Prérequis
- Node.js (version 14 ou supérieure)
- npm ou yarn
- Expo CLI

### Étapes d'installation

1. **Cloner le projet** (si applicable)
   ```bash
   git clone <url-du-projet>
   cd Lab7
   ```

2. **Installer les dépendances**
   ```bash
   npm install
   # ou
   yarn install
   ```

3. **Démarrer l'application**
   ```bash
   npx expo start
   ```

4. **Tester l'application**
   - Scanner le QR code avec l'application Expo Go (sur mobile)
   - Ou utiliser un émulateur iOS/Android

## 📝 Composants Développés

### 1. AppHeader
```jsx
// En-tête fixe avec titre de l'application
// Styles : fond sombre, texte clair, bordure inférieure
```

### 2. LoginScreen
```jsx
// Formulaire de connexion avec :
// - Champ email
// - Champ mot de passe (masqué)
// - Bouton de validation
// - Gestion d'état avec useState
// - Alertes de confirmation
```

### 3. WelcomeScreen
```jsx
// Écran d'accueil avec :
// - Message de bienvenue
// - Instructions
// - Champ de saisie pour le prénom
// - Gestion d'état avec useState
```

### 4. AppFooter
```jsx
// Pied de page fixe avec :
// - Copyright
// - Mention des droits réservés
// - Styles cohérents avec l'en-tête
```

## 🎨 Palette de Couleurs

| Couleur | Code | Utilisation |
|---------|------|-------------|
| Fond principal | #333333 | Arrière-plan des écrans |
| Texte principal | #EDEFEE | Titres et textes |
| Bordure | #EDEFEE | Bordures des champs |
| Fond des inputs | #FFFFFF | Champs de saisie |
| Texte des inputs | #000000 | Texte saisi |
| Texte secondaire | #999999 | Placeholders, sous-titres |

## 🔧 Gestion d'État

L'application utilise les hooks React pour gérer l'état local :

1. **LoginScreen** :
   ```javascript
   const [email, setEmail] = useState('');
   const [password, setPassword] = useState('');
   ```

2. **WelcomeScreen** :
   ```javascript
   const [firstName, onChangeFirstName] = useState('');
   ```

## 📱 Compatibilité

- **iOS** : Compatible avec iOS 11.0+
- **Android** : Compatible avec Android 5.0+
- **Web** : Fonctionne également en version web

## 🧪 Tests

Pour tester l'application :
1. Lancez l'application avec `npx expo start`
2. Testez le formulaire de connexion
3. Vérifiez que le champ de prénom garde bien l'état
4. Assurez-vous que le défilement fonctionne sur WelcomeScreen

## 🔄 Améliorations Possibles

1. **Validation avancée** : Ajouter une validation plus poussée des emails/mots de passe
2. **Navigation** : Implémenter une navigation complète entre différents écrans
3. **Persistance** : Sauvegarder les données localement
4. **Thèmes** : Ajouter le support des thèmes clair/sombre
5. **Internationalisation** : Ajouter le support multi-langues

## 📚 Démonstration 

<img width="1918" height="951" alt="Lab7 1" src="https://github.com/user-attachments/assets/1c71a192-50e7-461b-96ec-485a853a783d" />


<img width="959" height="470" alt="Lab7 2" src="https://github.com/user-attachments/assets/0d59a9a2-a306-4d2b-9906-4db9e17a73dd" />

## 👥 Auteurs

Réalisé par : Ettouyjer Yasmine

Encadré par : Pr.Mohamed Lechgar.

Date : le 08-01-2026

## 📄 Licence

Ce projet est créé à des fins éducatives dans le cadre d'un travail pratique.
