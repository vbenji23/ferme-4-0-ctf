# 🌻 Ferme 4.0 — CTF de l'exploitation agricole connectée

> CTF jouable directement dans le navigateur. La coopérative t'envoie auditer le **Domaine des Quatre Vents**, une ferme bourrée d'objets connectés, avant le Salon de l'Agriculture. Station météo, sondes LoRa, broker MQTT, serre pilotée, tracteur autonome : tout est sur le réseau, et rien n'a été sécurisé.

**▶️ Jouer :** https://vbenji23.github.io/ferme-4-0-ctf/

![Drapeaux](https://img.shields.io/badge/drapeaux-14-yellow) ![Catégorie](https://img.shields.io/badge/catégorie-IoT%20%2F%20web%20%2F%20radio-green) ![Stack](https://img.shields.io/badge/stack-HTML%2FJS%20sans%20dépendance-lightgrey)

---

## 🎯 Le principe

Tu es branché(e) sur la prise réseau du hangar avec un terminal d'audit. Tu explores le réseau `10.4.0.0/24`, tu trouves les drapeaux `FERME{...}` et tu les valides avec `valider FERME{...}` ou avec le champ en haut de la page.

Un **plan de la ferme** réagit à ta progression : les équipements que tu compromets s'allument, la serre se met à arroser, le tracteur change de rôle…

| Chapitre | Drapeaux | Notions travaillées |
|---|:-:|---|
| 🏚️ Arrivée | 1 | Se repérer dans le terminal |
| 🌦️ Station météo | 2 | Code source HTML, IDOR sur une API |
| 📡 Sondes LoRa | 2 | Trames radio non chiffrées, encodages (hex, base64, ROT13) |
| 🔌 Broker MQTT | 1 | Broker anonyme, joker `#`, messages retenus |
| 🌱 Serre pilotée | 2 | Commande d'un équipement par MQTT, identifiants par défaut |
| 🚜 Tracteur autonome | 3 | Dossier `.git` exposé, JWT forgé, routes d'administration |
| 🖥️ Gestion | 3 | Analyse de journaux, `robots.txt`, sauvegarde exposée, SSH |

## 🖥️ Le terminal

- `scan`, `curl` (avec `-u` et `-H`), `mqtt sub` / `mqtt pub`, `lora capture`, `ssh` ;
- `decode` / `encode` : hex, base64, base64url, ROT13 et lecture de JWT ;
- `ls -a`, `cd`, `cat`, `grep`, `head`, `tail`, `wc -l` et les pipes `|` ;
- complétion avec `Tab`, historique avec `↑ ↓`, `Ctrl+L` pour effacer l'écran.

Tape `help` pour la liste complète, `mission` pour les objectifs et `indice` si tu bloques : les indices sont progressifs.

Les drapeaux se valident dans **n'importe quel ordre**, et la progression est sauvegardée dans le navigateur.

## 📚 Objectif pédagogique

L'agriculture connectée accumule les défauts classiques de l'IoT : protocoles radio en clair, brokers ouverts, identifiants d'usine jamais changés, prestataires pressés. Chaque drapeau validé affiche **le correctif** à appliquer. À la fin du jeu, rédige le rapport d'audit comme si tu devais le rendre à la cliente.

## 🗂️ Structure du dépôt

```
ferme-4-0-ctf/
├── index.html   ← le jeu complet (moteur du terminal + données encodées)
├── README.md
└── LICENSE
```

Aucune dépendance : ouvre `index.html` dans un navigateur et c'est parti.

Les données du jeu sont encodées dans `index.html` pour que les drapeaux ne soient pas lisibles d'un coup d'œil dans le code source. **Ce n'est pas une vraie protection** : tout s'exécute côté client. Le but, c'est de jouer le jeu 😉

Pas de write-up publié : bloqué ? Tape `indice` dans le terminal.

## 🚀 Publier sur GitHub Pages

`Settings` → `Pages` → Source : `Deploy from a branch` → branche `main`, dossier `/ (root)`.

## ⚖️ Avertissement

Projet éducatif. La ferme, les personnes, les adresses et les équipements sont entièrement fictifs et simulés dans le navigateur. Les techniques présentées ne doivent être utilisées que sur des systèmes pour lesquels tu as une autorisation explicite.

---

Réalisé par **Benjamin Vincenti**, étudiant en cybersécurité à Guardia Cybersecurity School · [GitHub](https://github.com/vbenji23) · [TryHackMe](https://tryhackme.com/p/bvincenti)
