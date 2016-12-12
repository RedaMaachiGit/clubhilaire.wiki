**HowToDev**
Tout d'abords avant tout il faut bien s'assurer que l'on est à jour au niveau du code et pour cela il faut (sur SourceTree) cliquer sur RAPPATRIER / RÉCUPÉRER

Une fois que l'on est à jour et que l'on souhaite travailler sur une certaine fonctionnalité (une tache) il faut :

**Prérequis: Vérifier qu'une entrée correspond à notre tache sur l'onglet Issue (Sinon on la crée et on retiens son numéro) PS: On ne travaille pas à deux sur une Issue**

1. Créer une branche qui correspond à cette tache avant de commencer toute modification
    * Le nom d'une branche commence par PIFENomDeLaFonctionnalite#NumeroDeTache (pas d'accent, pas de tiret, pas de caractères spéciaux sauf le dièze...)
2. Faire toutes les modifications souhaitées organisé comme suit :
    * Des commits atomique et un push en fin de travail
3. Une fois la tache terminé créer une pull request (sur GitHub)
    * La branche base: est celle vers laquelle on veux merger, souvent la branche dev (sauf exception)
    * La branche compare: est celle sur laquelle on a travaillé tout le long
    * Si conflit il y a (OH MALHEUR..) il faut les corriger (Aller voir Reda il parait que quand il souffle sur SourceTree ça corrige les conflits)
4. Une fois et seulement une fois que la PullRequest a été validée par un collaborateur on peux la merge en toute sécurité et passer à la tache suivante