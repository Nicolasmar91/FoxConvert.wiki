# Données
### Les fichiers
il y a 3 fichiers qui regroupent les données principales de l'application.

**units.json** qui contient les informations de chaque unité

**categories.json** qui correspond à toutes les différentes catégories d'unités

**constants.json** qui contient la listes des constantes


Il y a deux autre fichiers qui servent à l'interface de l'application : 

**menu.json** qui contient la liste des entrés du menu et le lien vers la page en question

**translates.json** qui contient les traductions linguistique de l'IHM

### les traductions

la traduction de l'application se fait par remplacement. Au chargement du document, un script récupère tout les objet html présentant l'attribut "trad", il cherche la correspondance dans les traductions chargées selon la valeur de l'attribut "trad". Il remplace ensuite le innerHTML de l'élément par le contenu de la traduction



# Méthode de calcul

Chaque catégorie contient une unité dite "de référence", pour avoir un système le plus simple possible. Toutes unités, à un coefficient multiplicateur permettant de passé de l'unité de référence à l'unité cible (coef. = 1 pour l'unité de référence donc).

Pour passer d'une unité source à une autre, l'idée est de la convertir vers l'unité de référence de sa catégorie, puis de la reconvertir vers l'unité cible.


ce calcul n'est pas plus compliqué que : 

ValeurAConvertir * coefficientUnitéSource / coefficientUnitéCible = ValeurConvertie