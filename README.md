# APK Studio IDE — GitHub Builder Repository

Ce dépôt est le **moteur de compilation cloud** utilisé par l'application Android APK Studio IDE.
Il doit être créé séparément de l'application IDE.

## Mise en place
1. Créez un dépôt GitHub, par exemple `APK-Studio-IDE-GitHub-Builder` (privé recommandé).
2. Importez tous les fichiers de cette archive à la racine du dépôt.
3. Dans GitHub → Settings → Actions → General, autorisez les workflows et les permissions
   nécessaires pour créer des Releases (workflow permissions: Read and write).
4. Dans APK Studio IDE → Réglages, entrez `owner/APK-Studio-IDE-GitHub-Builder` comme dépôt de build.
5. Ajoutez un GitHub Personal Access Token dans l'IDE. Pour un token classique, accordez `repo`
   et `workflow`. Pour un token fine-grained, autorisez Contents (read/write), Actions (read/write)
   et Workflows (read/write). Le token est utilisé par l'IDE pour pousser le projet; le workflow
   utilise `GITHUB_TOKEN` pour publier l'APK.

## Flux
- APK Studio IDE pousse l'archive dans `builds/<build-id>/app.zip` et le JSON de configuration
  dans `builds/<build-id>/config.json`, `flutter.json` ou `native.json`.
- Le workflow adapté se déclenche sur le push de ce JSON.
- Il compile sur un runner GitHub-hosted puis crée une Release `apk-<build-id>` avec l'APK.
- L'IDE recherche cette Release et permet de télécharger le fichier.

## Workflows actuellement fournis
- `Build APK`: web / Capacitor (configuration `config.json`)
- `Build Flutter APK`: Flutter Android (`flutter.json`)
- `Build Android natif APK`: Kotlin / Java Android (`native.json`)\n- `Build React Native APK`: React Native Android (`react-native.json`)

Les workflows PC, Apple, React Native, Kivy/Pygame, Godot, LÖVE et Defold ne sont pas encore
fournis dans cette version. Les autres types ne doivent pas être considérés comme compilables
avant ajout de leurs pipelines.

## Sécurité
- Ne publiez jamais votre token GitHub dans le dépôt, dans `local.properties`, ou dans un fichier
  de configuration de projet.
- Gardez le dépôt Builder privé si vous préférez que les sources des projets restent privées.
- Les Releases sont créées par le workflow avec le token intégré `GITHUB_TOKEN`.
