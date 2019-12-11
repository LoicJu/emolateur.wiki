## 04.12.19
* Changé de méthode dans le parser. 
  * Avant : declaration : TYPE assignation
  * Après : declaration : NUM assignation / declaration : STR assignation / declaration : BOOL assignation

## 11.12.2019
* J'ai remarqué qu'il faut pouvoir reconnaître les string entre "". Pour l'instant, il les reconnaît comme des indentifiants.
* Pour faire ça, j'ai changé de méthode dans le parser :
  * Avant : declaration : NUM assignation / declaration : STR assignation / declaration : BOOL assignation
  * Après : declaration : NUM IDENTIFIFER NUMBER / declaration : STR IDENTIFIER STRING / declaration : BOOL IDENTIFIER BOOLEAN