# Instructions de réplication 

## Données

Les données suivantes sont nécessaires :

- module ISSP role of government 1996 (nom du fichier : ISSP-G 1996.sav)
- module ISSP role of government 2006 (nom du fichier : ISSP-G 2006.sav)
- module ISSP role of government 2016 (nom du fichier : ISSP-G 2016.sav)
- données du baromètre DREES 2000-2024 (nom du fichier : DREES.csv)

## Fonctionnement 

Le document Rnw crée des scripts R à partir des deux fichiers Rmd contenant l'essentiel du code, il est ensuite "tissé" via Sweave/knitr de façon à produire un document LaTeX compilable contenant tous les graphiques et les variables nécessaires. La compilation du document LaTeX permet d'obtenir le document pdf final. 
