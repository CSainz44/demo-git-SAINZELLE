TP04 : 

3. 14:37 : Git va faire un commit de fusion.

--> git lg
* 7a88b7c (HEAD -> main, feature-a) Ajout d'une ligne
* 7da572c Commit fichier.txt

4.Git n'a pas fait de git de fusion car il a effectué un Fast-forward. La branche main n'ayant pas fait de commit supplémentaire, Git a simplement déplacé son pointeur vers le dernier commit de feature-a.

6. Le commit de fusion possède 2 parents : 
$ git cat-file -p HEAD | grep parent
parent 3dbe8f1974f0d5f46c769ba0db1b707b189c81eb
parent 3328e51b73b1e1fd22faf9d2c69340b8e8121a5d

7.$ git lg
*   1bf7362 (HEAD -> main) Merge branch 'feature-b'
|\
| * 3328e51 (feature-b) Creation feature-b
* | 3dbe8f1 Modification main
|/
* 7a88b7c (feature-a) Ajout d'une ligne
* 7da572c Commit fichier.txt

9. Contenu du fichier exact : 

1ere ligne
2eme ligne
3eme ligne
4eme ligne5eme ligne
Modification de la ligne depuis main et feature-c

10. La commande pour terminer la fusion après avoir résolu le conflit et fait git add fichier.txt est : git commit -m "Resolution du conflit"

11. $ git log --oneline --graph --all
*   45e2c29 (HEAD -> main) Resolution du conflit feature-c
|\
| * 022ebe8 (feature-c) Modif fichier.txt feature-c
* | da18674 Modif fichier.txt main
|/
*   1bf7362 Merge branch 'feature-b'
|\
| * 3328e51 (feature-b) Creation feature-b
* | 3dbe8f1 Modification main
|/
* 7a88b7c (feature-a) Ajout d'une ligne
* 7da572c Commit fichier.txt
