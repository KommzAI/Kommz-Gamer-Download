<h1 align="center">
  Kommz Gamer
  <br>
  <small>Traduction vocale en temps réel pour le jeu</small>
</h1>

<p align="center">
  Français | <a href="README.md">English</a>
</p>

<p align="center">
  <a href="https://github.com/KommzAI/Kommz-Gamer-Download/releases/latest"><img src="https://img.shields.io/github/v/release/KommzAI/Kommz-Gamer-Download?style=for-the-badge&label=version" alt="Dernière version"></a>
  <a href="https://github.com/KommzAI/Kommz-Gamer-Download/releases"><img src="https://img.shields.io/github/downloads/KommzAI/Kommz-Gamer-Download/total?style=for-the-badge&label=téléchargements" alt="Téléchargements"></a>
  <img src="https://img.shields.io/badge/plateforme-Windows%2010%2F11-white?style=for-the-badge" alt="Windows 10/11">
  <a href="https://discord.gg/uv25d6uGKZ"><img src="https://img.shields.io/badge/Discord-rejoindre-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
</p>

# Kommz Gamer — Téléchargement

Dépôt public pour télécharger et installer **Kommz Gamer**, l'application qui traduit en temps réel le vocal de tes parties.
Ce dépôt héberge uniquement les **installateurs (releases)**, le guide de démarrage et l'aide au dépannage.

<p align="center">
  <a href="https://kommz.fr"><img src="https://img.shields.io/badge/site-kommz.fr-white?style=for-the-badge" alt="Site"></a>
</p>

## ⚡ C'est quoi Kommz Gamer ?

Tu joues avec des gens qui parlent une autre langue. Kommz Gamer **écoute le son du jeu, traduit ce que disent tes équipiers**, et l'affiche en sous-titres ou le lit à voix haute. Quand tu parles, il **traduit ta voix** et l'envoie à tes équipiers via un micro virtuel.

Conçu pour les **joueurs, les streamers et les équipes multilingues**.

**Essai gratuit de 24 h. Sans carte bancaire.**

---

## 💾 Téléchargement et installation

- **[Dernière version →](https://github.com/KommzAI/Kommz-Gamer-Download/releases/latest)**
- Windows 10 / 11 (64 bits)
- Tarifs et offres : [kommz.fr](https://kommz.fr)

1. Télécharge le `.exe` depuis la [page des releases](https://github.com/KommzAI/Kommz-Gamer-Download/releases/latest).
2. Vérifie le fichier (voir **Vérifier ton téléchargement** plus bas).
3. Lance-le. Windows peut afficher un avertissement SmartScreen (voir ci-dessous).
4. Démarre l'essai gratuit depuis l'application, ou saisis ta clé de licence.
5. Choisis tes langues et tes périphériques audio, puis lance la traduction.

### ⚠️ Avertissement Windows SmartScreen

L'installateur **n'est pas encore signé numériquement**. Windows peut afficher *« Windows a protégé votre ordinateur »*. C'est attendu pour une application récente et non signée. Pour continuer : clique sur **Informations complémentaires → Exécuter quand même**.

Pour cette raison, **vérifie l'empreinte SHA-256** du fichier téléchargé.

### 🔐 Vérifier ton téléchargement

Chaque page de release indique l'empreinte SHA-256 du `.exe`. Dans PowerShell :

```powershell
Get-FileHash .\Kommz_Gamer_V5.4.0.exe -Algorithm SHA256
```

La valeur doit être identique à celle de la page de release. Si ce n'est pas le cas, ne lance pas le fichier et préviens-nous sur Discord.

---

## 🔥 Fonctionnalités

| Fonctionnalité | Description |
|---|---|
| 🎧 **Mode écoute** | Capte le son du jeu / du vocal, reconnaît la parole, la traduit et l'affiche ou la lit. |
| 🎙 **Traduction push-to-talk** | Maintiens une touche, parle ta langue, tes équipiers entendent la traduction. |
| 🎮 **Préréglages de jeux** | Profils audio prêts à l'emploi pour 28 jeux afin de séparer les voix du bruit du jeu. |
| 🔊 **Voix** | Voix naturelles incluses. Le moteur optionnel **Kommz Voice** ajoute des voix expressives et clonées. |
| 🔄 **Mises à jour** | L'application détecte les nouvelles versions et vérifie l'empreinte de l'installateur avant de l'installer. |
| 🆓 **Essai gratuit** | 24 heures, sans carte bancaire. |

---

## 🧩 Configuration requise

- **Système :** Windows 10 / 11 (64 bits)
- **Réseau :** connexion internet obligatoire (reconnaissance vocale et traduction dans le cloud)
- **Audio :** un casque est recommandé pour éviter que le son du jeu repasse dans le micro
- **Pour parler à tes équipiers en jeu :** un câble audio virtuel comme [VB-Audio Virtual Cable](https://vb-audio.com/Cable/), pour que la voix traduite apparaisse comme un micro

---

## 🐛 Dépannage

#### ❌ SmartScreen bloque l'installateur
Clique sur **Informations complémentaires → Exécuter quand même**. Voir la section SmartScreen plus haut, et vérifie d'abord l'empreinte.

#### ❌ Mes équipiers n'entendent pas la voix traduite
1. Vérifie qu'un câble audio virtuel est installé.
2. Dans le jeu ou sur Discord, choisis la **sortie** du câble comme micro.
3. Dans Kommz Gamer, choisis le même câble comme sortie de la voix.

#### ❌ Rien n'est traduit
1. Vérifie ta connexion internet.
2. Vérifie que le bon **périphérique d'entrée** est sélectionné (le son du jeu pour le Mode écoute).
3. Vérifie les langues source et cible.

#### ❌ Problème de licence ou d'essai
Contacte-nous sur Discord avec le message affiché par l'application. Ne publie jamais ta clé de licence.

---

## 🧭 Ressources

- 🌐 [Site](https://kommz.fr)
- 💬 [Discord](https://discord.gg/uv25d6uGKZ) — aide, retours, feuille de route
- ❤️ [Patreon](https://www.patreon.com/KommzInnovations)
- 🐞 Signaler un bug : ouvre une [issue](https://github.com/KommzAI/Kommz-Gamer-Download/issues)

---

## ⚖️ Licence

Ce dépôt sert uniquement à la **distribution**.
L'application Kommz Gamer est un logiciel propriétaire © Kommz. Voir [LICENSE.txt](LICENSE.txt).
