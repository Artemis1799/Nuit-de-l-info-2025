# 🎮 Maya - Le Jeu du NIRD

En décembre 2025, mon équipe et moi avons participé à la Nuit de l'Info. Le principe est simple : on a une nuit entière pour créer un projet sur un thème donné. Cette année, le thème portait sur le numérique responsable, et plus particulièrement sur le NIRD (Numérique Inclusif, Responsable et Durable), un collectif d'étudiants qui promeut les logiciels libres et l'open source.

On a décidé de créer un jeu vidéo éducatif pour sensibiliser les joueurs aux enjeux du numérique responsable. L'idée était de rendre l'apprentissage fun en créant un RPG où vous devez convaincre le directeur d'un lycée d'adopter les logiciels libres.

**Vous pouvez tester le jeu ici :** https://mayalabeille.vercel.app

---

## 🎯 Le concept du jeu

Vous incarnez un membre du NIRD, et votre mission est de convaincre le Directeur du lycée d'adopter les logiciels libres dans son établissement. Pour y arriver, vous devez vous balader dans le lycée, discuter avec les différents personnages (profs, élèves, admin système...) pour apprendre des arguments et accumuler des connaissances.

Une fois que vous avez assez de connaissances (75% minimum) et au moins 2 sujets débloqués, vous pouvez affronter le Directeur dans un débat final. Attention, si vous répondez mal à ses questions, il va vous "roaster" et vous perdrez du moral. Si votre moral tombe à 0, c'est game over !

---

## 🕹️ Comment jouer

Les contrôles sont simples :
- **Flèches directionnelles** pour se déplacer
- **E** pour interagir avec les personnages et les objets
- **M** pour activer/désactiver le son

Vous avez deux stats principales à gérer :
- **❤️ Moral** : vos points de vie (si ça tombe à 0, c'est fini)
- **🧠 Connaissance** : votre niveau de savoir (il faut atteindre 75% pour convaincre le Directeur)

---

## 👥 Les personnages

Dans le lycée, vous allez croiser différents personnages qui vont vous apprendre des choses :

**Le Prof de Maths** est passionné par le Markdown. Il va vous expliquer pourquoi c'est un format de texte simple, écologique et pérenne.

**L'Admin Système** est l'expert technique du lycée. C'est lui qui va vous parler de la Forge nationale (une plateforme pour l'éducation), du RGPD et de Linux. Ses arguments sont indispensables pour le débat final.

**L'Élève Écolo** est engagé pour l'environnement. Il va vous sensibiliser à l'impact écologique du numérique et vous proposer une quête de reconditionnement d'ordinateur. Il parle aussi de souveraineté numérique.

**Les Fans de Windows** sont des élèves sceptiques. Vous devrez les convaincre des avantages de l'open source.

**La Femme Info** est la responsable informatique qui a des problèmes avec son PC. Peut-être que vous pouvez l'aider ?

**M. le Directeur** est le boss final. Il va vous tester avec des questions difficiles et il n'hésite pas à vous roaster si vous manquez de connaissances.

---

## 🌱 La quête de reconditionnement

L'Élève Écolo vous propose une quête optionnelle en 4 étapes :

1. **Récupérer un vieux PC** dans la salle informatique
2. **Effacer les données** de manière sécurisée (en respectant le RGPD)
3. **Réparer le PC** en le nettoyant et le dépoussiérant
4. **Livrer le PC** reconditionné à quelqu'un dans le besoin

Si vous complétez la quête, vous gagnez +20 de connaissance et vous débloquez le sujet "Reconditionnement" pour le débat final.

---

## 💻 Les interactions avec les ordinateurs

Dans le jeu, vous pouvez utiliser plusieurs ordinateurs :

**Les PC Windows** vous permettent d'ouvrir le Bloc-notes pour lire des fichiers, d'utiliser l'Invite de commandes (cmd), et de lire la Lettre du NIRD qui explique votre mission. Il y a même une option secrète pour installer Linux !

**Les PC Linux** ont un terminal Ubuntu fonctionnel.

**Le vieux PC** (pour la quête) affiche un écran bleu (BSOD) si vous n'êtes pas en train de faire la quête. Sinon, vous pouvez jouer à un mini-jeu de nettoyage.

---

## ⚔️ Le débat final avec le Directeur

Le "combat" final se passe sous forme de dialogue. Le Directeur vous pose des questions, et vous devez choisir les bonnes réponses :

- Si vous répondez bien, vous gagnez des points d'argument et votre combo augmente
- Si vous répondez mal, vous perdez du moral et le Directeur vous roast
- Enchaîner les bonnes réponses augmente vos gains grâce au système de combo
- Si votre moral tombe à 0, c'est game over

Pour gagner, vous devez avoir au moins 75% de connaissance et avoir débloqué au moins 2 sujets différents. Selon votre score final, vous aurez différentes fins : victoire totale (le Directeur est complètement convaincu), victoire partielle (il accepte d'essayer un logiciel libre), ou game over.

---

## 🏆 Les défis de la Nuit de l'Info

Pendant la nuit, il y avait plusieurs défis à réaliser. On en a choisi deux :

**Le défi "Chat'bruti"** : on devait créer un chatbot complètement à côté de la plaque. Pour le trouver, il faut parler avec le professeur Jean-Michel Sagesse, en bas à gauche de la carte. Contrairement aux autres éléments interactifs qui brillent, lui est bien caché !

**Le défi "Snake"** : on devait cacher un jeu Snake dans notre projet. Pour y accéder, il faut aller sur l'ordinateur du directeur et entrer le mot de passe "snake" (que vous pouvez trouver dans le fichier "secret" d'un ordinateur du CDI). Une fois connecté, allez sur Linux et vous pourrez jouer au Snake.

---

## 🎓 Ce qu'on apprend dans le jeu

Le jeu aborde plusieurs thématiques importantes :

Les **logiciels libres et l'open source** comme alternatives aux solutions propriétaires. Le **RGPD et la protection des données** pour comprendre l'importance de la vie privée. L'**écologie numérique** et l'impact environnemental de l'informatique. La **souveraineté numérique** et l'indépendance technologique de la France. L'**économie circulaire** avec le reconditionnement et la seconde vie des appareils. Les **formats ouverts** comme le Markdown pour la pérennité des documents.

---

## 🛠️ Aspects techniques

On a développé le jeu avec **Godot Engine 3.x**, un moteur de jeu open source (évidemment !). Le langage utilisé est le GDScript, et on a exporté le jeu en HTML5 pour qu'il soit jouable directement dans le navigateur.

Le projet est structuré de manière assez classique pour un jeu Godot, avec une scène principale, des scripts pour les PNJ, le joueur, les interfaces de dialogue et d'ordinateur, et tous les assets graphiques.

---

## 📜 L'équipe

Ce projet a été réalisé par :
- Amine Belhaj
- Alexandre Couton
- Antoine Chamet
- Bilal Kigmou
- Luca Vallet
- Simon Williams
- Ziyad Bouqualba

Projet développé lors de la Nuit de l'Info 2025 sur le thème du NIRD (Numérique Inclusif, Responsable et Durable).

*🐧 Vive le libre !*