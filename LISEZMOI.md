### Origine de GPL_Torture

Ce projet est né d'une discussion sur le site [linuxfr.org](http://linuxfr.org/news/sortie-de-ghc-8-2-1) sur la supposition que le choix d'un langage de programmation, qu'il soit compilé (avec ou sans GC) ou interprété, ait une influence significative sur les performances en lecture / écriture sur un système de fichier. Il est apparu qu'il n'existait que très peu de benchmarks comparant la performance d'exécutables codés pour une tâche identique dans divers langages.

Ainsi est né l'idée de ce test simulant un générateur de blog statique dont les billets, tous identiques, en guise de _Lorem Ipsum_ , afficheraient le contenu de la licence GPL version 3. D'où le nom _GPL Torture_ !

### Structure de GPL_torture

Ce projet a deux parties :

1. Le _frontend_ : interface utilisateur qui ne sert juste qu'à recueillir les choix de l'utilisateur puis à lui délivrer les résultats. Il est codée en Fortran mais aurait pu l'être tout aussi bien en C. Le _frontend_, après une période de mise au point, ne devrait plus évoluer dans le futur (sauf en cas d’internationalisation).

2. Le _backend_ : est un assortiment de routines écrites en divers langages de programmation exécutant toutes strictement la même tache de génération de billets de blog statique. Cette partie sera en perpétuel changement en fonction des apports de contributeurs dans un langage de programmation donné.

### Cahier des charges du _frontend_

Le _frontend_ recueil le nombre de billets à générer de la part de l'utilisateur. Il veille à ce qu'il y ait de la place suffisante sur le système de fichier. Il enclenche ensuite un _timer_ et transmet l'ordre de génération à la routine choisie par l'utilisateur. Une fois la tâche effectuée par la routine, il arrête le _timer_ et délivre les résultats à l'utilisateur. Enfin, soit il détruits les fichiers générés soit il les regroupe dans un fichier archive.

### Cahier des charges du _backend_

Les routines de génération des billets devront exister au moins en version mono-thread ou mono-processus dans un langage de programmation donné. Il pourra donc exister des variantes (à langage de programmation égal) en fonction des possibilités matérielles de la plateforme de test.

Pour plus de clarté, le _frontend_ transmettra le nombre de billets à générer à la routine du _backend_ de manière identique à toutes les autres quel que soit le langage. Ainsi la routine n'aura qu'à acquérir ce nombre et à charger dans sa mémoire le fichier contenant le texte de la licence GPL (sa taille est connue par avance).

### Avancement du projet

Grosse interrogation sur la nature de l'interface utilisateur : ligne de commande ou console ? Tout en anglais ou bien internationalisation en fonction de la variable d'environnement LANG ?

### Événements notables
  2017-08-24 : Apport de la routine en Haskell par Guibou.   
  2017-09-16 : Réécriture totale pour intégrer les appels système fork(), execvp() et wait().
 


