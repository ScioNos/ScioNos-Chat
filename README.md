<p align="center"><img src="./logo.svg" alt="" width="72" height="72"></p>
<h1 align="center">ScioNos Chat</h1>
<p align="center"><a href="#français">Français</a> · <a href="#english">English</a> · <a href="https://github.com/ScioNos/ScioNos-Chat/releases">Téléchargements / Downloads</a></p>

## 1.0.0 · Version stable / Stable release

| Plateforme / Platform | Téléchargement / Download | Prérequis / Requirements |
|---|---|---|
| Windows x64 | [Installateur / Installer · EXE](https://github.com/ScioNos/ScioNos-Chat/releases/download/v1.0.0/ScioNos-1.0.0-Windows-x64-setup.exe) | Microsoft Edge WebView2 |
| Linux x86_64 | [AppImage](https://github.com/ScioNos/ScioNos-Chat/releases/download/v1.0.0/ScioNos-1.0.0-linux-x86_64.AppImage) | GTK 3 · WebKitGTK 4.1 |
| macOS Apple Silicon | [DMG](https://github.com/ScioNos/ScioNos-Chat/releases/download/v1.0.0/ScioNos-1.0.0-macos-arm64.dmg) | Apple Silicon · arm64 |

[SHA-256](https://github.com/ScioNos/ScioNos-Chat/releases/download/v1.0.0/SHA256SUMS.txt) · [Instructions / Release notes](https://github.com/ScioNos/ScioNos-Chat/releases/tag/v1.0.0) · [Changements / Changelog](./CHANGELOG.md)

## Français

Discutez avec un modèle d’IA depuis votre ordinateur. Retrouvez vos conversations, explorez plusieurs réponses à partir du même message et posez des questions sur vos PDF.

### Premiers pas

1. Choisissez le fichier de votre système dans le tableau. Avant une mise à jour, fermez ScioNos et sauvegardez votre profil. Il n’y a pas de ZIP portable Windows pour cette version. Les archives **Source code** de GitHub contiennent la documentation de ce dépôt.
2. Dans ScioNos Chat, ouvrez **Accès aux services** et sélectionnez [UNCSR](https://uncsr.ch) ou [RouterLab](https://routerlab.ch). Saisissez votre clé API personnelle pour ce service, vérifiez l’accès et choisissez un modèle.
3. Créez une conversation. Pour essayer la lecture de PDF, joignez un document et demandez « Quelle est la date limite indiquée dans ce document ? Cite la page. » Ouvrez la page citée pour vérifier la réponse.

### Vos données et vos coûts

L’historique et les pièces jointes restent enregistrés sur votre ordinateur. **Les réponses sont générées à distance.** À chaque envoi, le service choisi reçoit votre demande et le contexte nécessaire, qui peut inclure des messages précédents, des images ou des extraits de PDF. Les appels peuvent être facturés par votre fournisseur. N’envoyez que des contenus que vous pouvez partager avec lui.

La recherche web et les outils peuvent transmettre des données à d’autres services. Vérifiez les autorisations pour chaque envoi. Ne publiez jamais votre clé API, vos conversations ou vos sauvegardes dans un signalement.

### Mises à jour

La recherche automatique consulte GitHub au démarrage. Vous pouvez la désactiver sous **Paramètres → À propos / Mises à jour**. Le canal stable est sélectionné par défaut. Choisissez **Préversions et versions stables** pour suivre les versions alpha et bêta. L’installation reste manuelle.

<details>
<summary>Vérification des téléchargements</summary>

Les empreintes SHA-256 des trois fichiers figurent dans [`SHA256SUMS.txt`](https://github.com/ScioNos/ScioNos-Chat/releases/download/v1.0.0/SHA256SUMS.txt). Nous avons vérifié que les trois fichiers téléchargés depuis GitHub correspondent aux originaux.

**Sur Mac**, cette version utilise une signature ad hoc. Si macOS indique qu’il ne peut pas vérifier l’identité du développeur, ce message ne signifie pas à lui seul qu’un logiciel malveillant a été détecté. [Comprendre les messages de macOS](https://support.apple.com/fr-fr/102445)

**Windows** · L’installateur ne porte pas de signature d’éditeur.

</details>

[Licence PolyForm Perimeter 1.0.1](./LICENSE) · [Composants tiers](./NOTICES.md)

---

## English

Chat with AI models from your desktop. Find past conversations, explore different replies from the same message and ask questions about your PDFs.

### Getting started

1. Choose your download from the table above. Before updating, quit ScioNos and back up your profile. This release has no portable Windows ZIP. The **Source code** archives contain this repository’s documentation.
2. Open **Accès aux services** in ScioNos Chat. Choose [UNCSR](https://uncsr.ch) or [RouterLab](https://routerlab.ch), enter your personal API key for that service, verify access and select a model.
3. Start a conversation. To try PDF chat, attach a document and ask “What deadline does this document specify? Cite the page.” Open the cited page to check the answer.

### Privacy and costs

Your history and attachments are stored on your computer. **Responses are generated remotely.** When you send a message, the selected provider receives your request and the context needed to respond. This may include earlier messages, images or PDF excerpts. Your provider may charge for requests. Only send content you are allowed to share with that provider.

Web search and tools may send data to other services. Check permissions for each message. Never include API keys, conversations or backups in a public issue.

### Updates

Automatic checks contact GitHub at startup. You can disable them in **Paramètres → À propos / Mises à jour**. The stable channel is selected by default. Select **Préversions et versions stables** to receive alpha and beta updates. Installation is manual.

<details>
<summary>Download verification</summary>

You can find the SHA-256 checksums for all three files in [`SHA256SUMS.txt`](https://github.com/ScioNos/ScioNos-Chat/releases/download/v1.0.0/SHA256SUMS.txt). We verified that all three downloads from GitHub match the original files.

**On Mac**, this version uses an ad hoc signature. If macOS says it can’t verify the developer’s identity, that message alone doesn’t mean it detected malware. [About macOS alerts](https://support.apple.com/en-us/102445)

**Windows** · The installer has no publisher signature.

</details>

[PolyForm Perimeter License 1.0.1](./LICENSE) · [Third-party components](./NOTICES.md)
