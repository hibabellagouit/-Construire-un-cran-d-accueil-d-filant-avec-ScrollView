## 📱 Écran d’accueil défilant avec ScrollView (React Native)
## 📖 Présentation

Ce laboratoire montre comment transformer un écran d’accueil fixe en un écran défilant en utilisant le composant ScrollView de React Native.

L’écran affiche un texte volontairement long, avec une grande taille de police, dépassant la hauteur de l’écran. L’objectif est de permettre à l’utilisateur de faire défiler le contenu tout en conservant une bonne lisibilité, notamment grâce à une barre de défilement blanche adaptée à un thème sombre.

## 🎯 Objectifs

Remplacer un conteneur fixe (View) par un conteneur défilant (ScrollView).

Permettre le défilement vertical d’un contenu long.

Personnaliser l’apparence de l’indicateur de défilement.

Comprendre les différences d’usage entre View et ScrollView.

Tester le comportement sur émulateur ou appareil réel.

## ✅ Prérequis

Un projet React Native existant (Expo ou React Native CLI).

Un composant WelcomeScreen fonctionnel affichant un texte long.

Connaissances de base sur :

Les composants fonctionnels (function Component() { ... })

Les composants View et Text

Les imports et exports de modules.

L’écran d’accueil est affiché dans App.js via le composant WelcomeScreen.

## 🗂️ Structure initiale
## 📄 WelcomeScreen.js (avant modification)
import * as React from 'react';
import { View, Text } from 'react-native';

export default function WelcomeScreen() {
  return (
    <View style={{ flex: 1 }}>
      <Text
        style={{
          padding: 40,
          fontSize: 50,
          color: '#EDEFEE',
          textAlign: 'center',
        }}
      >
        Bienvenue dans l’application Mobile Academy.
        Ce texte d’accueil est assez long et dépasse la hauteur de l’écran.
      </Text>
    </View>
  );
}

📄 App.js
import * as React from 'react';
import { View } from 'react-native';

import AppHeader from './components/AppHeader';
import AppFooter from './components/AppFooter';
import WelcomeScreen from './WelcomeScreen';

export default function App() {
  return (
    <>
      <View style={{ flex: 1, backgroundColor: '#495E57' }}>
        <AppHeader />
        <WelcomeScreen />
      </View>
      <AppFooter />
    </>
  );
}


⚠️ Problème : le texte est trop grand et ne peut pas être entièrement lu sans défilement.

🛠️ Étape 1 — Rendre l’écran défilant
## 🎯 Objectif

Remplacer le composant View par ScrollView afin de permettre le défilement vertical.

## ✅ Modifications
import * as React from 'react';
import { ScrollView, Text } from 'react-native';

export default function WelcomeScreen() {
  return (
    <ScrollView style={{ flex: 1 }}>
      <Text
        style={{
          padding: 40,
          fontSize: 50,
          color: '#EDEFEE',
          textAlign: 'center',
        }}
      >
        Bienvenue dans l’application Mobile Academy.
        Ce texte est volontairement long afin de démontrer le défilement vertical.
      </Text>
    </ScrollView>
  );
}

## 📝 Explication

ScrollView permet de faire défiler le contenu.

flex: 1 permet au composant d’occuper toute la hauteur disponible.

Le défilement s’active automatiquement lorsque le contenu dépasse la taille de l’écran.

🎨 Étape 2 — Personnaliser la barre de défilement
🎯 Objectif

Rendre l’indicateur de défilement blanc pour assurer une bonne visibilité sur fond sombre.

## ✅ Modification
<ScrollView indicatorStyle="white" style={{ flex: 1 }}>

📝 Explication

indicatorStyle="white" force la couleur de la barre de défilement.

Cela améliore le contraste et la lisibilité sur un fond foncé.

## ▶️ Étape 3 — Tester l’application
🚀 Lancer le projet
npm install
npx expo start

🔍 Vérifications

Ouvrir l’application sur un émulateur ou un smartphone.

Faire défiler le texte verticalement.

Vérifier que tout le contenu est accessible.

Observer la barre de défilement blanche.

Vérifier la fluidité du défilement.

## 📌 Récapitulatif

À la fin de ce lab :

✅ Le contenu long est affiché dans un ScrollView.
✅ Le texte n’est plus tronqué.
✅ Le défilement est fluide et ergonomique.
✅ L’indicateur de scroll est visible sur fond sombre.
✅ Cette approche est réutilisable pour tout écran contenant beaucoup de contenu.

## 🎓 Compétences validées

Choisir le bon composant conteneur (View vs ScrollView).

Configurer les propriétés essentielles (style, indicatorStyle).

Tester le comportement d’une interface mobile.

Structurer une interface React Native simple et efficace.
<img width="1366" height="728" alt="localhost_8081 - Google Chrome 09_01_2026 13_58_36" src="https://github.com/user-attachments/assets/1999091a-6dba-4b17-9a1e-c5b0363914ee" />
