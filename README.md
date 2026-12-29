<p align="center"><img src="./logo.svg" alt="" width="72" height="72"></p>
<h1 align="center">ScioNos Chat</h1>
<p align="center"><a href="#français">Français</a> · <a href="#english">English</a> · <a href="https://github.com/ScioNos/ScioNos-Chat/releases">Téléchargements / Downloads</a></p>

## 1.0.0-alpha.14 · Préversion / Preview

> **macOS** · La signature est ad hoc. Apple n’a pas notarisé cette version. Gatekeeper l’a refusée lors du contrôle. Ne désactivez pas les protections de macOS.
>
> **macOS** · This build is ad hoc signed and has no Apple notarization. Gatekeeper rejected it during testing. Keep macOS security protections enabled.

| Plateforme / Platform | Téléchargement / Download | Prérequis / Requirements |
|---|---|---|
| Windows x64 | [Installateur / Installer · EXE](https://github.com/ScioNos/ScioNos-Chat/releases/download/v1.0.0-alpha.14/ScioNos-1.0.0-alpha.14-Windows-x64-setup.exe) | Microsoft Edge WebView2 |
| Windows x64 | [Portable · ZIP](https://github.com/ScioNos/ScioNos-Chat/releases/download/v1.0.0-alpha.14/ScioNos-1.0.0-alpha.14-Windows-x64.zip) | Microsoft Edge WebView2 |
| Linux x86_64 | [AppImage](https://github.com/ScioNos/ScioNos-Chat/releases/download/v1.0.0-alpha.14/ScioNos-1.0.0-alpha.14-linux-x86_64.AppImage) | GTK 3 · WebKitGTK 4.1 |
| macOS Apple Silicon | **Gatekeeper refuse cette version / Gatekeeper rejects this build** · [DMG](https://github.com/ScioNos/ScioNos-Chat/releases/download/v1.0.0-alpha.14/ScioNos-1.0.0-alpha.14-macos-arm64.dmg) | Apple Silicon · arm64 |

[SHA-256](https://github.com/ScioNos/ScioNos-Chat/releases/download/v1.0.0-alpha.14/SHA256SUMS.txt) · [Instructions / Release notes](https://github.com/ScioNos/ScioNos-Chat/releases/tag/v1.0.0-alpha.14) · [Changements / Changelog](./CHANGELOG.md)

## Français

Discutez avec un modèle d’IA depuis votre ordinateur. Retrouvez vos conversations, explorez plusieurs réponses à partir du même message et posez des questions sur vos PDF.

Les paquets Windows et Linux sont non signés. Vérifiez le SHA-256 avant l’ouverture. En cas d’alerte, arrêtez-vous.

### Premiers pas

1. Choisissez le fichier de votre système dans le tableau. Pour le ZIP Windows, extrayez tout le contenu avant d’ouvrir `ScioNos.exe`. Les archives **Source code** de GitHub contiennent la documentation de ce dépôt.
2. Dans ScioNos Chat, ouvrez **Accès aux services** et sélectionnez [UNCSR](https://uncsr.ch) ou [RouterLab](https://routerlab.ch). Saisissez votre clé API personnelle pour ce service, vérifiez l’accès et choisissez un modèle.
3. Créez une conversation. Pour essayer la lecture de PDF, joignez un document et demandez « Quelle est la date limite indiquée dans ce document ? Cite la page. » Ouvrez la page citée pour vérifier la réponse.

### Vos données et vos coûts

L’historique et les pièces jointes restent enregistrés sur votre ordinateur. **Les réponses sont générées à distance.** À chaque envoi, le service choisi reçoit votre demande et le contexte nécessaire, qui peut inclure des messages précédents, des images ou des extraits de PDF. Les appels peuvent être facturés par votre fournisseur. N’envoyez que des contenus que vous pouvez partager avec lui.

La recherche web et les outils peuvent transmettre des données à d’autres services. Vérifiez les autorisations pour chaque envoi. Ne publiez jamais votre clé API, vos conversations ou vos sauvegardes dans un signalement.

### Mises à jour

La recherche automatique consulte GitHub au démarrage. Vous pouvez la désactiver sous **Paramètres → À propos / Mises à jour**. Le canal stable est sélectionné par défaut. Choisissez **Préversions et versions stables** pour suivre les versions alpha et bêta. L’installation reste manuelle.

[Licence PolyForm Perimeter 1.0.1](./LICENSE) · [Composants tiers](./NOTICES.md)

---

## English

Chat with AI models from your desktop. Find past conversations, explore different replies from the same message and ask questions about your PDFs.

Windows and Linux packages are unsigned. Check the SHA-256 before opening a file. Stop if you receive a security warning.

### Getting started

1. Choose your download from the table above. For the Windows ZIP, extract all files before opening `ScioNos.exe`. The **Source code** archives contain this repository’s documentation.
2. Open **Accès aux services** in ScioNos Chat. Choose [UNCSR](https://uncsr.ch) or [RouterLab](https://routerlab.ch), enter your personal API key for that service, verify access and select a model.
3. Start a conversation. To try PDF chat, attach a document and ask “What deadline does this document specify? Cite the page.” Open the cited page to check the answer.

### Privacy and costs

Your history and attachments are stored on your computer. **Responses are generated remotely.** When you send a message, the selected provider receives your request and the context needed to respond. This may include earlier messages, images or PDF excerpts. Your provider may charge for requests. Only send content you are allowed to share with that provider.

Web search and tools may send data to other services. Check permissions for each message. Never include API keys, conversations or backups in a public issue.

### Updates

Automatic checks contact GitHub at startup. You can disable them in **Paramètres → À propos / Mises à jour**. The stable channel is selected by default. Select **Préversions et versions stables** to receive alpha and beta updates. Installation is manual.

[PolyForm Perimeter License 1.0.1](./LICENSE) · [Third-party components](./NOTICES.md)
