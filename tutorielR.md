
***

# Installation de R

L’installation de l’environnement R se fait en deux étapes : 
-	Tout d'abord, installer le langage R, repérer la version appropriée au système d’exploitation utilisé : https://cran.rstudio.com/ 
-	Installer l’environnement de développement et de compilation R , RStudio, repérer la bonne version pour son système d’exploitation, installer la version « Free » :  https://rstudio.com/products/rstudio/download/#download 

Il est aussi possible de passer par l'environnement Anaconda

## Utilisation de librairies
Lors de l’utilisation de RStudio, on sera toujours amené à installer des packages pour pouvoir exploiter les différentes fonctionnalités d’analyse statistiques et de production de graphiques.   
> Pour installer un nouveau package, il faut cliquer sur « Tools /Install packages » ou bien, si le cas se présente, il suffit de cliquer sur le message (warning) qui s’affiche en haut de l’éditeur, invitant à installer le package manquant qui vient d’être appelé dans le programme.

## Obtenir de l'information 
De nombreuses informations sont disponibles en ligne - un premier point d'entrée est la page [Support de RStudio](https://support.rstudio.com/hc/en-us/categories/200035113-Documentation)

De nombreux tutoriaux existent sur le web, vous trouverez dans la page [[tutos R sur le web |tutosRWeb]] des liens qui ont plus à vos enseignants ou à vos collègues. 

# Premiers pas avec R 
Faire ici copie d'écran ou aller voir la [CheatSheet de l'environnement RStudio (IDE)](https://support.rstudio.com/hc/en-us/categories/200035113-Documentation)

> L’éditeur de code peut être utilisé comme calculateur. Créer un nouveau fichier « R script » et nommez le « basics.R », sauvegarder. De manière générale, pour chaque nouvelle section de ce tutoriel, il sera plus pratique de créer un script spécifique. 
 
Entrez l’instruction suivante, puis sélectionnez-là et appuyer sur exécuter « run » :
 
   `4+4+5` 

> Vous remarquerez que vous pouvez aussi utiliser la console comme calculateur. Entrez l’instruction de calcul précédente et appuyez sur la touche « Entrée » du clavier. 

> Saisir du code dans la console n’est pas intéressant. On saisira du code dans l’éditeur de code et on utilisera la console pour appeler le code (ex. appel de fonctions avec arguments).  

> Les opérateurs arithmétiques sont les mêmes que pour la plupart des langages de programmation : 

`+ - / * ^`

> Mettre des espaces dans les instructions ne change pas leur sens, mais attention, R est sensible à la casse (caractères majuscules/minuscules).  

## Création d’objets 
Presque tout ce que l’on veut faire dans R passe par des objets :
* Un objet de donnée, qui représente une collection de données qu’on veut utiliser ensemble. Cela peut être :  
   * L’ensemble d’un data set (jeu de données)
   * Le résultat d’un calcul
   * Une sous-partie d’un data set ayant des caractéristiques spécifiques 

* Un objet peut avoir plusieurs propriétés/classes qui déterminent ce que l’on peut faire avec les données.
  * Exemple d’une classe d’objets classique : « data.frame ». La plupart des fonctions R utilisent cette classe. 
  * Similaire à un fichier Excel, utilise des colonnes pour les variables et des lignes pour les observations 

* Un objet de classe, probablement le plus simple, est le vecteur (vector ->). C’est une collection de valeurs d’une même classe.
  * Si on ajoute une dimension temporelle à un vecteur on obtient la classe times series data (ts) 
  * Pour assigner une valeur à un objet, on utilise le symbole flèche dans les deux sens `->`, `<-`, le signe `=`, ou encore la fonction `assign()`  
  * Pour former un vecteur on utilise la fonction générique `c()`

Créez un premier objet, et observer ce que vous obtenez dans l’onglet « Environnement » :

     x <- c(4,5,6)  
     c(2,5.3, 6) -> y 
     assign('x', c(4,5,6))
     x  # pour afficher la valeur de x dans la console

Autres fonctions :
     
     # lister l’ensemble des objets créés 
     ls() 
     # ou encore :
     objects()
     # supprimer des objets déjà créés
     rm('x')

Traitement sur les vecteurs, observez à chaque fois ce que retournent ces instructions 

    X = c(y,5,y)
    sum(X)
    sqrt(X)
    X[1]
    newObject<- X< 5 ; newObject

***
> Pour importer un dataset manquant, il est toujours possible de l'importer avec le bouton de l'environnement, ou directement avec une commande ressemblant à `mesDiamants <- read.csv(url("https://github.com/tidyverse/ggplot2/raw/master/data-raw/diamonds.csv"))`


# Classification : méthode des k plus proches voisins (KNN)

-	Lisez en premier lieu la documentation disponible dans R sur la méthode KNN.
-	Créer de préférence un nouveau script « knn.R ».
-	Tester ensuite les instructions ci-après une à une.

Un exemple de test est fourni, avant de lancer le test pensez à situer avant ce point dans le graphique. 

    ?mtcars
    attach(mtcars)
    
    library(lattice)
    
    ##create a model to classify the number of cylinders according to weight and mpg
      # see documentation on xyplot
      # groups = grouping variable, distinguish different groups by varying graphical parameters like color and line type
      # pch, cex  =  points characteristics
      # auto.key = automatically produce a suitable legend in conjunction with a grouping variable
    
    ?with # for documentation
    with(mtcars, xyplot(wt~mpg, groups = cyl, auto.key = TRUE, pch=20, cex=3))
    
    # for knn, we need to get the library class
    library(class)
    ?knn
    
    train <- cbind(mpg,wt) # data frame for training
    test <- c(26,2.2) # test data
    
    knn(train, test, cl=cyl, k=2, prob = T)
    #prob = proportion of votes for the winning class (value 1 means there is 100% of votes for that class)
    