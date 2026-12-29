# audio2gp — installation pour Windows

Écrit une tablature Guitar Pro (`.gp5`) à partir des pistes séparées d'un morceau : guitares, basse, batterie, voix.
Tout se passe sur votre ordinateur. Le résultat est un brouillon à relire dans votre éditeur de tablatures.

## Installer

**Avec Katana Studio** : l'appli le télécharge et ouvre la fenêtre d'installation.

**Sans lui** : téléchargez le `.zip` de la
[dernière version](https://github.com/k-bres/audio2gp-installer/releases/latest), décompressez-le et lancez
`audio2gp.cmd`. Le programme n'est pas signé : Windows peut demander une confirmation.

La fenêtre vérifie la carte graphique, donne les liens pour accepter les conditions du modèle MuScriptor et créer un
jeton Hugging Face « read », puis télécharge le reste. Le jeton ne sert qu'à ce téléchargement : il n'est pas gardé.

Il faut :

- Windows 10 ou 11 ;
- une carte graphique NVIDIA (GTX 10xx ou plus récente, 3 Go de mémoire, pilote récent) ;
- environ 9 Go de place et une connexion internet ;
- un compte Hugging Face gratuit.

Le modèle [MuScriptor medium](https://huggingface.co/MuScriptor/muscriptor-medium) est sous licence CC BY-NC 4.0 :
pas d'usage commercial. Il n'est pas dans l'archive.

## Utiliser

Le mode d'emploi de la commande est dans le `README.md` de l'archive.

Pour enlever audio2gp, supprimez le dossier `%LOCALAPPDATA%\audio2gp`, et le dossier choisi à l'installation si vous
l'aviez mis ailleurs.

Ce dépôt ne contient que les versions publiées du programme.
