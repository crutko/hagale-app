# Hágale

Une appli Android gratuite pour les francophones qui veulent progresser en **espagnol de Colombie**, celui qu'on entend vraiment dans la rue.

![Écrans d'exemple](apercu.png)

## Ce qu'elle fait

- **Leçons courtes** : 23 leçons d'environ 6 minutes (phrases, grammaire, dictée, oral), dont trois consacrées au parler de **Medellín** : le *vos*, le *pues* et les mots paisas.
- **Révisions espacées** : une erreur revient le lendemain, une bonne réponse de plus en plus tard.
- **Prononciation** : 8 sons difficiles pour un francophone. L'appli montre les mots que le téléphone n'a pas compris.
- **Écoute en direct** : l'espagnol s'écrit au fil de la conversation, avec la traduction française dessous et une note sur les expressions colombiennes. Sous Android 13 ou plus récent, une option expérimentale amplifie les voix éloignées.
- **Mode IA, facultatif** : l'écoute en direct peut passer par Gemini, qui transcrit et traduit en tenant compte du contexte. Voir plus bas.
- **Rappel quotidien**, si vous l'activez.

Pas de compte, pas de publicité.

## Ce qu'il faut

- Un téléphone sous **Android 8 ou plus récent**.
- L'application **Google**, pour la reconnaissance vocale, et une voix espagnole (**Synthèse vocale Google**). Elles sont déjà présentes sur la plupart des téléphones.
- Une connexion internet pour le premier lancement et, en général, pour la reconnaissance vocale.

Il n'y a pas de version iPhone.

## Installation

1. Sur votre téléphone, ouvrez la page **[Releases](../../releases/latest)**.
2. Sous **Assets**, téléchargez **`hagale.apk`**. Ne prenez pas « Source code ».
3. Ouvrez le fichier téléchargé. Si Android le demande, autorisez votre navigateur ou votre gestionnaire de fichiers à installer des applis, puis revenez en arrière.
4. Touchez **Installer**.
5. Au premier lancement, en wifi, allez dans **Réglages > Télécharger maintenant** pour préparer la traduction.

L'icône est une bulle jaune sur fond vert. Si vous ne la voyez pas, cherchez dans les dossiers de l'écran d'accueil, par exemple « Autres applis ».

## Si l'installation échoue

**« Problème d'analyse du package » ou fichier refusé**
Vérifiez que votre téléphone est sous Android 8 ou plus récent, puis retéléchargez le fichier.

**Avertissement de Play Protect**
Il peut s'afficher parce que l'appli ne vient pas du Play Store. Si vous choisissez de continuer, touchez **Plus de détails**, puis **Installer quand même**.

**« L'appli n'a pas été installée »**
Certains téléphones bloquent l'installation sans dire pourquoi (c'est arrivé sur un Realme 8). L'installation depuis un ordinateur Windows a résolu le problème :

1. Sur le téléphone, dans **Paramètres > À propos**, touchez 7 fois le **numéro de build** (ou « numéro de version »).
2. Dans **Options pour les développeurs**, activez **Débogage USB**.
3. Sur l'ordinateur, téléchargez les [SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) de Google et décompressez-les.
4. Copiez `hagale.apk` dans le dossier `platform-tools`.
5. Branchez le téléphone, choisissez **Transfert de fichiers** et acceptez la demande de débogage.
6. Dans ce dossier, cliquez dans la barre d'adresse, tapez `cmd`, validez, puis lancez :

   ```
   adb devices
   adb install -r hagale.apk
   ```

   Si la première commande affiche `unauthorized`, acceptez la demande sur l'écran du téléphone et recommencez.
7. Quand `Success` s'affiche, désactivez le débogage USB.

## Activer le mode IA (facultatif)

L'appli fonctionne sans. Pour l'activer :

1. Dans **Réglages > Mode IA (Gemini)**, touchez **Obtenir une clé** et connectez-vous avec un compte Google.
2. Créez une clé, copiez-la, revenez dans l'appli et collez-la.
3. Touchez **Vérifier et activer**.

Une clé gratuite est limitée par un quota quotidien fixé par Google. Le texte arrive par passages de 6 à 12 secondes, et une connexion internet est nécessaire. **Ne partagez jamais votre clé** : elle est liée à votre compte.

## Mise à jour

Téléchargez la nouvelle version et installez-la **par-dessus** l'ancienne, sans désinstaller : votre progression est conservée.

## Micro et vie privée

- L'appli n'enregistre aucun son. Elle garde sur le téléphone votre progression et le texte des écoutes, que vous pouvez supprimer.
- La reconnaissance vocale est assurée par le service du téléphone, en général celui de Google, qui peut recevoir le son pour le transcrire.
- **Mode IA** : le son de l'écoute en direct est envoyé à Gemini, de Google. Avec une clé gratuite, Google peut l'utiliser pour améliorer ses produits, et des personnes peuvent le consulter. Évitez-le pour une conversation confidentielle. La clé reste sur votre téléphone.
- Sans le mode IA, la traduction est faite par [Google Traduction](https://cloud.google.com/translate) avec ML Kit, sur le téléphone. Ce composant peut transmettre à Google des données techniques d'utilisation.
- Si la sauvegarde Android est activée, les données de l'appli peuvent être copiées sur votre compte Google.
- **Prévenez les personnes présentes** avant de lancer l'écoute en direct, et respectez la loi de votre pays.

## Limites connues

- L'écoute en direct marche mieux quand la personne est proche du téléphone et qu'il y a peu de bruit. Quelques mots peuvent se perdre entre deux phrases.
- Les leçons ont été écrites avec l'aide d'une intelligence artificielle et peuvent contenir des erreurs.
- La traduction automatique est assez littérale et peut se tromper. Ne vous y fiez pas pour une question médicale, juridique ou financière.
- L'exercice de prononciation vérifie si vous êtes compris, pas la finesse de l'accent.

## Signaler un problème

Ouvrez une **[Issue](../../issues)** en indiquant le modèle du téléphone, la version d'Android et le message affiché. Les corrections d'espagnol sont les bienvenues aussi, surtout de la part de Colombiens.
