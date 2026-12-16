TP05 :
------------------------------------------------------------------------------------------------------------
TP05 :

3. Prédiction : Je pense que le nom affiché sera origin/main. Il désigne la branche distante main du dépôt origin qui est mon dépôt GitHub, que ma branche locale main suit grâce à l'option -u de la commande git push.

git remote -v : 
origin  git@github.com:CSainz44/demo-git-SAINZELLE.git (fetch)
origin  git@github.com:CSainz44/demo-git-SAINZELLE.git (push)

git branch -vv : 
feature-a 7a88b7c Ajout d'une ligne
  feature-b 3328e51 Creation feature-b
  feature-c 022ebe8 Modif fichier.txt feature-c
* main      05e4991 [origin/main] Ajout du journal.md


7. 17:55 , Je pense qu'il y aura une avance rapide car le dépot local n'a pas de nouveau commit depuis le dernier push.

Git a bien effectué une avance rapide, le dépôt local n'avait pas de nouveaux commits et le dépôt distant contenait simplement un commit supplémentaire. 

8.Après le git fetch, un nouveau commit sera présent sur origin/main, mais pas encore sur ma branche locale main, car git fetch récupère les modifications du dépôt distant sans modifier directement ma branche locale.

git log --oneline --all --graph : 

* 82ac5f5 (origin/main, origin/HEAD) Add second modification note to README
| * 0f40c57 (HEAD -> main) Modif et ajout journal TP04 et TP05
|/
* 283da6f Add modification note in README.md
* 42ed587 Creation du README.ME
* e6ed32d Création du README.md
* 05e4991 Ajout du journal.md
*   45e2c29 Resolution du conflit feature-c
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

11. csain@Ordi_Chlo MINGW64 ~/OneDrive/Documents/DevOps/tp-02-zones-git/merge-lab (main)
$ git push origin main
To github.com:CSainz44/demo-git-SAINZELLE.git
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to 'github.com:CSainz44/demo-git-SAINZELLE.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. If you want to integrate the remote changes,
hint: use 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.


13. 22:13 Je pense git push --force-with-lease va refuser le push. Le poste B vient de publier le commit B1 sur GitHub, mais le poste A n'a pas encore actualisé sa référence origin/main, rien ne sera validé.

Réponse de Git Verbatim : csain@Ordi_Chlo MINGW64 ~/OneDrive/Documents/DevOps/tp-02-zones-git/merge-LAB (main)
$ git push --force-with-lease origin main
To github.com:CSainz44/demo-git-SAINZELLE.git
 ! [rejected]        main -> main (stale info)
error: failed to push some refs to 'github.com:CSainz44/demo-git-SAINZELLE.git'

Git a bien refusé le push dans ce message. 

14. Si je relance git push --force-with-lease,cela sera validé puisque origin/main connait maintenant le commit B1, cependant cela pourrait écraser l'historique distant et faire disparaitre B1 de la brance main sur GitHub.

15. la commande rebase m'a affiché "Current branch main is up to date"
Le rebase n'a donc pas été effectué, car un commit de fusion avait déja intégré les modifications locales et distantes. Le commit B1 et le commit X étaient donc deja présents dans l'historique commun. 
La correction du message de X n'a pas été perdue dans mon historique actuel, car le commit X est toujours visible.

18. URL de l'Issue : https://github.com/CSainz44/demo-git-SAINZELLE/issues/1

URL du commit : https://github.com/CSainz44/demo-git-SAINZELLE/commit/d22517e