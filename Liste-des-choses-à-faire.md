* :warning: fusionner les fichiers test_game1.c et test_game2.c -> test_game.c (penser au Makefile)
* :warning: fusionner les fichiers test_piece1.c et test_piece2.c -> test_piece.c (penser au Makefile)
* :warning: fusionner les fichiers ane-rouge.c et rush-hour.c -> play.c (penser au Makefile)
* ajouter la fonction qui lit une configuration :<br>
  file format :<br>
  first line : <grid_width> <grid_height><br>
  second line : <number of pieces><br>
  next lines (1 line per piece) :<br>
  x y width height can_move_x can_move_y <br>
  exemple : https://moodle1.u-bordeaux.fr/mod/resource/view.php?id=104226
* (OPT) ajouter une fonction qui crée une configuration en demandant d'entrer des valeurs
* faireu ne fonction qui clean le buffer stdin automatiquement (regarder dans play.c)
* après la fusions des tests, importer test_piece.c dans test_game.c et appellé le main de test_piece dans test_game.c afin d'effectuer un seul test
* faire une grille plus grande dans test_piece fonction test_intersect:<br>
  vérifier que ça retourne pas true pour une piece de coordonné (81,9) et une autre piece de coordonnée (8,19)<br>
* regarder poruquoi il y a du code non executé selon gcov dans test_piece.c
* dans new_game, faire attention à ce que la liste de piece soit valide (valide = pas deux fois la même piece, aucunes pièces qui s'intersectent, pas de piece en dehors de la grille) et afficher un message d'erreur sinon.
* ajouter un dossier 'configuration' qui contiendrai plusieurs configurations pour jouer.
* (vérif) voir si on peut factoriser du code dans test_game2
* (opt) ajouter une fonction échec (failure (char* msg)) qui retourne un message d'erreur
* (opt) permettre de quitter le jeu rush hour / ane rouge pendant une partie
* SOLVEUR : Alexandre et Ny andry
* Interface Graphique (optionnelle mais importante) : Alexandre + ?...