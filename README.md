# 🎮 Maya - The NIRD Game

In December 2025, my team and I participated in the Nuit de l'Info (Night of Computer Science). The concept is simple: we had one entire night to create a project based on a given theme. This year, the theme was about responsible digital technology, and more specifically about NIRD (Inclusive, Responsible and Sustainable Digital), a student collective that promotes free and open source software.

We decided to create an educational video game to raise awareness about responsible digital technology issues. The idea was to make learning fun by creating an RPG where you have to convince a high school principal to adopt free software.

**You can test the game here:** https://mayalabeille.vercel.app

---

## 🎯 The game concept

You play as a member of NIRD, and your mission is to convince the school's Principal to adopt free software in their institution. To succeed, you need to walk around the school, talk to different characters (teachers, students, system admin...) to learn arguments and accumulate knowledge.

Once you have enough knowledge (75% minimum) and at least 2 unlocked topics, you can face the Principal in a final debate. Be careful, if you answer their questions incorrectly, they will "roast" you and you'll lose morale. If your morale drops to 0, it's game over!

---

## 🕹️ How to play

The controls are simple:
- **Arrow keys** to move
- **E** to interact with characters and objects
- **M** to enable/disable sound

You have two main stats to manage:
- **❤️ Morale**: your health points (if it drops to 0, it's over)
- **🧠 Knowledge**: your level of understanding (you need to reach 75% to convince the Principal)

---

## 👥 The characters

In the school, you'll meet different characters who will teach you things:

**The Math Teacher** is passionate about Markdown. He'll explain why it's a simple, ecological, and sustainable text format.

**The System Admin** is the school's technical expert. He'll tell you about the national Forge (an education platform), GDPR, and Linux. His arguments are essential for the final debate.

**The Eco Student** is committed to the environment. He'll raise your awareness about the ecological impact of digital technology and offer you a computer refurbishing quest. He also talks about digital sovereignty.

**The Windows Fans** are skeptical students. You'll need to convince them of the advantages of open source.

**The IT Manager** is the person in charge of IT who has problems with her PC. Maybe you can help her?

**The Principal** is the final boss. He'll test you with difficult questions and won't hesitate to roast you if you lack knowledge.

---

## 🌱 The refurbishing quest

The Eco Student offers you an optional quest in 4 steps:

1. **Retrieve an old PC** from the computer lab
2. **Erase the data** securely (respecting GDPR)
3. **Repair the PC** by cleaning and dusting it
4. **Deliver the refurbished PC** to someone in need

If you complete the quest, you gain +20 knowledge and unlock the "Refurbishing" topic for the final debate.

---

## 💻 Interactions with computers

In the game, you can use several computers:

**Windows PCs** allow you to open Notepad to read files, use Command Prompt (cmd), and read the NIRD Letter that explains your mission. There's even a secret option to install Linux!

**Linux PCs** have a functional Ubuntu terminal.

**The old PC** (for the quest) displays a blue screen (BSOD) if you're not doing the quest. Otherwise, you can play a cleaning mini-game.

---

## ⚔️ The final debate with the Principal

The final "battle" takes place as a dialogue. The Principal asks you questions, and you must choose the right answers:

- If you answer correctly, you gain argument points and your combo increases
- If you answer incorrectly, you lose morale and the Principal roasts you
- Chaining correct answers increases your gains thanks to the combo system
- If your morale drops to 0, it's game over

To win, you must have at least 75% knowledge and have unlocked at least 2 different topics. Depending on your final score, you'll get different endings: total victory (the Principal is completely convinced), partial victory (they agree to try free software), or game over.

---

## 🏆 The Nuit de l'Info challenges

During the night, there were several challenges to complete. We chose two of them:

**The "Chat'bruti" challenge**: we had to create a completely off-topic chatbot. To find it, you need to talk to Professor Jean-Michel Sagesse, at the bottom left of the map. Unlike other interactive elements that glow, he's well hidden!

**The "Snake" challenge**: we had to hide a Snake game in our project. To access it, you need to go to the Principal's computer and enter the password "snake" (which you can find in the "secret" file on a library computer). Once logged in, go to Linux and you can play Snake.

---

## 🎓 What you learn in the game

The game addresses several important topics:

**Free and open source software** as alternatives to proprietary solutions. **GDPR and data protection** to understand the importance of privacy. **Digital ecology** and the environmental impact of computing. **Digital sovereignty** and France's technological independence. **Circular economy** with refurbishing and giving devices a second life. **Open formats** like Markdown for document sustainability.

---

## 🛠️ Technical aspects

We developed the game with **Godot Engine 3.x**, an open source game engine (obviously!). The language used is GDScript, and we exported the game to HTML5 so it can be played directly in the browser.

The project is structured in a fairly classic way for a Godot game, with a main scene, scripts for NPCs, the player, dialogue and computer interfaces, and all the graphic assets.

---

## 📜 The team

This project was created by:
- Amine Belhaj
- Alexandre Couton
- Antoine Chamet
- Bilal Kigmou
- Luca Vallet
- Simon Williams
- Ziyad Bouqualba

Project developed during the Nuit de l'Info 2025 on the theme of NIRD (Inclusive, Responsible and Sustainable Digital).

*🐧 Long live free software!*