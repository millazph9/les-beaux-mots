# Les Beaux Mots

Un jeu de mots entre amis : une lettre est tirée, chacun écrit le plus beau mot qu'il connaît avec cette lettre, et l'appli compte les points.

## Mettre l'appli en ligne avec GitHub Pages (gratuit)

1. Sur github.com, crée un nouveau dépôt **public** nommé `beaux-mots`.
2. Clique sur **Add file → Upload files** et glisse tous les fichiers du dossier (index.html, sw.js, manifest.json, mqtt.min.js, README.md et les 3 images .png). Si un ancien fichier peerjs.min.js est encore dans le dépôt, tu peux le supprimer : il ne sert plus.. Valide avec **Commit changes**.
3. Va dans **Settings → Pages**. Dans « Branch », choisis `main` et le dossier `/ (root)`, puis clique sur **Save**.
4. Attends 1 à 2 minutes. Ton lien sera : `https://TON-PSEUDO.github.io/beaux-mots/`

## L'installer sur le téléphone

- **iPhone** : ouvre le lien dans **Safari**, puis Partager → **Sur l'écran d'accueil**.
- **Android** : ouvre le lien dans **Chrome**, puis menu ⋮ → **Ajouter à l'écran d'accueil** (ou **Installer l'application**).

Envoie le lien à tes amis pour qu'ils fassent pareil.

## Les deux façons de jouer

- **Sur un seul téléphone** : on se passe le téléphone. Ça marche même sans internet.
- **Chacun son téléphone** : une personne crée un salon et donne le code de 4 lettres, les autres touchent « Rejoindre un salon ». Il faut internet (Wi-Fi ou 4G). Les téléphones communiquent via un relais public gratuit (broker.emqx.io), sans compte. L'hôte doit garder l'appli ouverte et l'écran allumé pendant toute la partie : c'est son téléphone qui garde les scores. Les messages du jeu passent par un serveur public : n'y écrivez rien de privé.

## Les points

| Ce qui compte | Points |
|---|---|
| Mot accepté | +1 |
| Longueur : 5-6 / 7-8 / 9-11 / 12 lettres et plus | +1 / +2 / +3 / +4 |
| Lettres rares (J, K, Q, W, X, Y, Z) | +2 par lettre, 3 max |
| Accents et ligatures (é, è, ç, œ…) | +1 par accent, 2 max |
| Musicalité (voyelles et consonnes qui alternent) | +1 ou +2 |
| Sonorité douce (ou, eau, ai, oi, ll, ss…) | +1 |
| Coup de cœur de la manche | +3 |
| Mot contesté ou déjà dit | 0 |

## Le Petit Bac

Uniquement en mode « chacun son téléphone ». L'hôte touche « Créer un salon Petit Bac », choisit le nombre de manches et le temps, puis peut retirer ou ajouter des catégories (12 maximum) pendant que les amis rejoignent le salon.

- Tout le monde remplit les catégories en même temps.
- Le premier qui a tout rempli touche STOP : la manche s'arrête pour tous. Sinon, elle s'arrête à la fin du chrono.
- Points automatiques : réponse que personne d'autre n'a donnée = 2, réponse donnée par plusieurs = 1, case vide ou mauvaise lettre = 0.
- Les réponses sont comparées sans les majuscules, les accents, les articles (le, la, les…) ni le pluriel.
- Un mot qui n'existe pas peut être contesté : il passe à 0.

## Les Mots Mêlés

De 2 à 4 joueurs, chacun sur son téléphone, chacun sa couleur (corail, bleu, vert, violet). L'hôte touche « Créer un salon Mots Mêlés » et choisit la taille :

| Grille | Mots | Directions | Difficulté |
|---|---|---|---|
| Petite 8×8 | 6 mots de 4 à 6 lettres | gauche → droite, haut → bas | facile |
| Moyenne 11×11 | 10 mots de 4 à 8 lettres | + diagonales | moyen |
| Grande 14×14 | 15 mots de 3 à 12 lettres | les 8 directions, à l'envers aussi | très dur : lettres de remplissage tirées des mots cachés et faux débuts de mots |

- Tout le monde cherche en même temps. Pour prendre un mot : glisser le doigt de la première à la dernière lettre, ou toucher la première lettre puis la dernière.
- Le premier qui trouve un mot le gagne : il prend sa couleur dans la grille et dans la liste.
- La partie se termine quand tous les mots sont trouvés. Si vous bloquez, l'hôte peut révéler les mots restants.
- Celui qui a trouvé le plus de mots gagne.
