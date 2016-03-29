* fusionner les fichiers test_game1.c et test_game2.c ->
* fusionner les fichiers test_piece1.c et test_piece2.c
* après la fusions des tests, importer test_piece.c dans test_game.c et appellé le main de test_piece dans test_game.c afin d'effectuer un seul test
* faire une grille plus grande dans test_piece fonction test_intersect:
* 1. vérifier que ça retourne pas true pour une piece de coordonné (81,9) et une autre piece de coordonnée (8,19)