# Pinea : le bingo de ton année 2027

**Tes envies de l'année, dans une grille de bingo.** Tu places 24 envies dans une grille de 5 sur 5 (voir un lever de soleil, aller 5 fois au ciné, courir 10 km), puis tu les coches au fil de 2027. Une ligne, une colonne ou une diagonale pleine, et les fruits éclatent en 3D pendant que Pino, l'ananas de l'app, fait la fête avec toi.

**Jouer dans le navigateur : [timo322.github.io/pinea-site/app](https://timo322.github.io/pinea-site/app/)**
Bientôt sur Google Play et l'App Store.

![Pinea](readme/feature-graphic.png)

| La grille | Un bingo | Les idées |
|---|---|---|
| ![Grille](readme/1-grid.png) | ![Bingo](readme/2-bingo.png) | ![Idées](readme/3-idees.png) |

| La frise des souvenirs | L'image à partager |
|---|---|
| ![Progression](readme/4-progression.png) | ![Partage](readme/5-partage.png) |

## Ce que fait l'app

- **Une grille à ton rythme.** Des envies simples ou de vrais défis, avec un compteur pour celles qui se répètent (2 sur 5, 3 sur 5…). Pas de date limite, sauf si tu en veux une. La grille peut rester à moitié vide.
- **Panne d'idées ?** 120 idées classées par thème et par difficulté. Le bouton « Surprends-moi » remplit les cases vides.
- **Le côté jeu.** Des points, 9 niveaux, 14 badges et 12 bingos possibles, chacun fêté une seule fois. Une envie abandonnée devient une « nouvelle graine », avec une autre idée à la place.
- **Les souvenirs.** Une photo et une note après chaque case, une frise de l'année, et un bilan en décembre qui célèbre ce que tu as vécu, quel que soit ton score.
- **Le partage.** Après un bingo, une image au format story. Tu choisis ce qu'elle montre.
- **Aucune culpabilité.** Pas de série perdue, pas de rouge d'échec, pas de message qui fait la morale.

## Tes données restent chez toi

Pas de compte à créer. Tout reste sur le téléphone et marche sans connexion. Une sauvegarde en fichier permet de changer d'appareil sans perdre son année.

Sur iPhone, la version navigateur s'ajoute à l'écran d'accueil depuis Safari (Partager, puis « Sur l'écran d'accueil »). Elle n'envoie pas de rappels, et ses données restent dans Safari : pense à faire une sauvegarde de temps en temps.

## Fabrication

Expo, React Native et TypeScript. La 3D tourne avec React Three Fiber, et Pino a été modélisé dans Blender. Les animations passent par Reanimated.

## Ce dépôt

Il contient le site public de Pinea :
- [l'accueil](https://timo322.github.io/pinea-site/) ;
- [la politique de confidentialité](https://timo322.github.io/pinea-site/confidentialite.html) ;
- [l'aide](https://timo322.github.io/pinea-site/support.html) ;
- la version navigateur, dans `app/`.

Contact : komlanmathe2@gmail.com
