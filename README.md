# 🧮 Mon Assistant Magique des Maths

> Une application web interactive et dynamique pour aider les enfants (7-8 ans) à apprendre les mathématiques en s'amusant — spécialement conçue pour les enfants avec de l'hyperactivité (TDAH).

---

## 📖 Table des matières

- [Aperçu](#-aperçu)
- [Public cible](#-public-cible)
- [Fonctionnalités](#-fonctionnalités)
- [Modes de jeu](#-modes-de-jeu)
- [Installation](#-installation)
- [Utilisation](#-utilisation)
- [Structure du projet](#-structure-du-projet)
- [Personnalisation](#-personnalisation)
- [Accessibilité et TDAH](#-accessibilité-et-tdah)
- [Technologies](#-technologies)
- [Licence](#-licence)

---

## 🎯 Aperçu

**Mon Assistant Magique des Maths** est une application HTML/CSS/JavaScript autonome qui fonctionne entièrement dans le navigateur, sans serveur ni connexion Internet requise après le premier chargement.

Contrairement aux applications éducatives traditionnelles, celle-ci est pensée pour les enfants **hyperactifs** : exercices courts, feedback immédiat, récompenses visuelles fréquentes, et un rythme soutenu qui capte l'attention.

---

## 👦 Public cible

- Enfants de **6 à 8 ans**
- Enfants avec **TDAH / hyperactivité**
- Enfants ayant besoin d'une **stimulation constante** pour rester concentrés
- **Parents** souhaitant réviser les maths de façon ludique à la maison
- **Enseignants** cherchant des activités rapides pour la classe

---

## ✨ Fonctionnalités

| Fonctionnalité | Description |
|----------------|-------------|
| ⏱️ **Chrono visuel** | Affiche le temps écoulé en direct — motive l'enfant à aller vite |
| 🔥 **Système de série (streak)** | Compte les bonnes réponses consécutives — l'enfant veut battre son record |
| ⚡ **Bonus vitesse** | Étoile supplémentaire si réponse en moins de 10 secondes |
| 🔊 **Lecture vocale** | Toutes les instructions se lisent à voix haute |
| 💡 **Indices adaptés** | Aide progressive sans donner la réponse directement |
| 🎉 **Récompenses visuelles** | Confettis, étincelles, animations à chaque succès |
| 🎨 **Design énergique** | Couleurs vives, animations, pas de temps mort |
| 📱 **Responsive** | Fonctionne sur ordinateur, tablette et smartphone |

---

## 🎮 Modes de jeu

### 🧩 Problèmes énigmes
Des petites histoires avec des nombres à trouver. L'enfant doit lire, comprendre et calculer.

**Exemple** : *"Pierre achète 10 pommes. Il en mange la moitié. Il en donne 2 à un ami. Sur le chemin, il en échappe 3. Combien lui reste-t-il de pommes ?"*

**Objectif pédagogique** : Compréhension de problèmes, calculs en plusieurs étapes, logique.

### ⚡ Calcul rapide
Des opérations simples (addition, soustraction, multiplication, division) avec des boutons de réponse. Pas besoin de taper au clavier — on clique directement.

**Objectif pédagogique** : Mémorisation des tables, fluidité du calcul mental, vitesse de réponse.

### 🧠 Logique et suites
Trouver la suite de nombres ou résoudre des énigmes logiques.

**Exemple** : *"2, 4, 8, 16, 32, ..."* ou *"Je suis un nombre. Si tu me multiplies par 4, j'ai 36. Qui suis-je ?"*

**Objectif pédagogique** : Raisonnement logique, reconnaissance de patterns, pensée déductive.

### 👀 Comptage visuel
Compter des objets représentés par des emojis (pommes, étoiles, cœurs, billes...).

**Objectif pédagogique** : Comptage concret, multiplication (groupes d'objets), géométrie de base.

---

## 🚀 Installation

### Méthode 1 : Ouverture directe (recommandée)
1. Télécharge le fichier `assistant_maths_enfant.html`
2. Double-clique dessus ou fais un clic droit → **Ouvrir avec** → Ton navigateur préféré

### Méthode 2 : Hébergement local
```bash
# Ouvre dans le navigateur
open assistant_maths_enfant.html        # macOS
xdg-open assistant_maths_enfant.html    # Linux
start assistant_maths_enfant.html       # Windows
```

### Méthode 3 : Serveur local (pour développement)
```bash
python -m http.server 8000
# Puis ouvre http://localhost:8000
```

### Méthode 4 : Ouvrir directement de mon github
clique sur le lien suivant: https://richerrail.github.io/assistantmagiquemaths/

> ⚠️ **Note** : La synthèse vocale nécessite une interaction utilisateur initiale (clic sur la page) sur certains navigateurs modernes.

---

## 🕹️ Utilisation

1. **Choisis un mode de jeu** en cliquant sur une des 4 cartes colorées
2. **Écoute l'instruction** en cliquant sur le bouton 🔊
3. **Réponds au problème** :
   - **Problèmes / Logique / Visuel** : Écris le nombre dans la case et appuie sur Entrée ou clique ✅
   - **Calcul rapide** : Clique directement sur le bon nombre
4. **Vérifie ta réponse** avec le bouton ✅
5. **Demande de l'aide** 💡 si tu es bloqué
6. **Passe au suivant** ➡️ quand c'est juste !

---

## 📁 Structure du projet

```
mon-assistant-maths/
├── assistant_maths_enfant.html    # Application complète (HTML/CSS/JS)
├── README.md                       # Ce fichier
└── LICENSE                         # Licence MIT
```

> L'application est volontairement contenue dans un seul fichier HTML pour faciliter le partage et l'utilisation sans dépendances.

---

## 🎨 Personnalisation

### Ajouter de nouveaux exercices

Ouvre le fichier HTML et modifie l'objet `exercises` dans la balise `<script>` :

```javascript
var exercises = {
    problems: [
        {
            instruction: "Ton instruction",
            problem: "Ton problème avec des nombres...",
            answer: 42,                    // La réponse (nombre entier)
            hint: "Un indice pour aider",
            visual: ["&#127822;"],         // Emojis visuels (optionnel)
            explanation: "42 est la réponse !"  // Explication après succès
        }
    ],
    quick: [ /* ... */ ],
    logic: [ /* ... */ ],
    visual: [ /* ... */ ]
};
```

### Modifier les couleurs

Dans la section `<style>`, change les variables CSS `--primary`, `--secondary`, `--accent`, etc.

### Changer la voix

La synthèse vocale utilise les voix du système. Tu peux ajuster la vitesse (`rate`) et la hauteur (`pitch`) dans la fonction `speakText()`.

---

## ♿ Accessibilité et TDAH

L'application intègre plusieurs fonctionnalités spécifiques pour les enfants hyperactifs :

- **⏱️ Chrono visible** — L'enfant voit le temps passer, ce qui crée un défi motivant
- **🔥 Série (streak)** — Les bonnes réponses consécutives sont comptées, encourageant la persévérance
- **⚡ Bonus vitesse** — Récompense les réponses rapides (moins de 10 secondes)
- **🎯 Exercices courts** — 6 problèmes par niveau pour éviter la fatigue
- **📢 Feedback immédiat** — Pas d'attente, la réponse est validée instantanément
- **🎨 Design énergique** — Couleurs vives, animations, pas de temps mort
- **🔊 Lecture vocale** — Pour les enfants qui lisent lentement ou préfèrent l'oral
- **🖱️ Interaction simple** — Clics larges, pas de manipulation complexe
- **💡 Indices progressifs** — Aide sans frustration

---

## 🛠️ Technologies

- **HTML5** — Structure sémantique
- **CSS3** — Variables CSS, Flexbox, Grid, animations @keyframes
- **Vanilla JavaScript** — Aucune dépendance externe
- **Web Speech API** — Synthèse vocale native du navigateur
- **Google Fonts** — Police Comic Neue

### Compatibilité navigateurs

| Navigateur | Support |
|------------|---------|
| Chrome / Edge | ✅ Complet |
| Firefox | ✅ Complet |
| Safari | ✅ Complet |
| Chrome Android | ✅ Complet |
| Safari iOS | ✅ Complet |

---

## 🙏 Remerciements

- Police [Comic Neue](https://github.com/crozynski/comicneue) par Craig Rozynski
- Emojis open source pour les éléments visuels
- Les orthophonistes et éducateurs spécialisés TDAH pour leurs retours

---

## 📬 Contact & Contributions

Les contributions sont les bienvenues ! Si tu souhaites :
- Ajouter de nouveaux exercices
- Améliorer l'accessibilité
- Traduire l'application
- Signaler un bug

N'hésite pas à ouvrir une *issue* ou une *pull request*.

---

## 📄 Licence

Ce projet est sous licence **MIT** — voir le fichier [LICENSE](LICENSE) pour plus de détails.

---

## Soutenez le projet

<p align="center">
  <a href="https://www.buymeacoffee.com/richerrailk" target="_blank" rel="noopener noreferrer">
    <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee">
  </a>
</p>

---

<p align="center">
  🔥 Bat ton record de série et deviens un champion des maths ! 🔥
</p>
