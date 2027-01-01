# Contours actifs sans bords (ACWE)

[English version](README.md)

Une implémentation en Python des contours actifs sans bords, d'après [Chan et Vese (2001)](https://doi.org/10.1109/83.902291).
La méthode sépare un objet du fond : une courbe se déforme jusqu'à ce que chaque côté ait une teinte aussi uniforme que possible.

**Le script publié ne fonctionne pas tel quel.** Voir [Erreurs connues](#erreurs-connues).

Projet de traitement d'images, Sorbonne Université, printemps 2021. Travail à deux : programme et présentation.
L'étude de cas explique la méthode : [français](https://tferhat.com/me/fr/projets/contours-actifs) · [anglais](https://tferhat.com/me/en/projects/contours-actifs).

## Ce que fait le code

Tout est dans `Active_Contour_Without_Edges.py`.

1. `initialize` trace le cercle de départ sous forme d'une fonction, `phi` : positive à l'intérieur, négative à l'extérieur.
2. `acwe` calcule la teinte moyenne de chaque côté de la courbe, puis met `phi` à jour selon l'écart de chaque pixel avec les deux moyennes.
3. `curvature_central` calcule la courbure, qui sert à garder la courbe lisse.

La présentation montre des résultats sur des images du laboratoire. Ces images ne sont pas dans le dépôt.

## Le lancer

Le script importe NumPy, Matplotlib, OpenCV, Pillow et SciPy. Les deux derniers ne servent pas. Les versions n'ont pas été notées.

```bash
python Active_Contour_Without_Edges.py --image image.png --x_center 100 --y_center 100 --radius 50
```

C'est la commande prévue. Aujourd'hui, elle s'arrête sur la première erreur ci-dessous.

## Erreurs connues

Essai du 1er janvier 2027 avec Python 3.12, en corrigeant une erreur à la fois dans une copie séparée. Le code publié ici n'a pas changé.

Trois erreurs arrêtent le script, dans cet ordre :

| Ligne | Problème |
|---|---|
| 50 | Un bloc de texte mal placé provoque une `IndentationError`. |
| 173 | Avec OpenCV, `img.size` est un seul nombre. La hauteur et la largeur sont dans `img.shape`. |
| 69 | `idx`, la liste des pixels à mettre à jour, n'est jamais défini, dans aucun commit. |

D'autres erreurs faussent le résultat :

- Lignes 122 et 123 : `fx`, `fy` et l'entrée sont le même tableau. Les deux gradients sont mélangés, et `phi` est écrasé pendant le calcul.
- Ligne 186 : `mu=0` désactive la pénalité de longueur. Rien ne garde donc la courbe lisse.
- Ligne 186 : les valeurs sont fixées. Les options `--time-step`, `--lambda1` et `--lambda2` n'ont aucun effet.

Il n'y a ni image d'exemple, ni résultat attendu, ni test.
