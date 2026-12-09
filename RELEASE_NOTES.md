# [GMAO] [1.2.2] - Import en masse des lots complet - Conversion PDF de la fiche ticket limitée aux documents GMAO

Description : l'import en masse des lots crée de nouveau toutes les lignes du fichier, et la conversion en PDF depuis la fiche ticket laisse les documents des autres modules (Digirisk) à leur propre module.

**Cette version demande Saturne 23.13.0 ou supérieur.**

## Améliorations & corrections

### Inventaire

* L'import en masse des lots perdait la première ligne de données du fichier : un fichier de 3 lots n'en créait que 2. Toutes les lignes sont maintenant importées.

### Documents de la fiche ticket

* La conversion en PDF depuis la fiche ticket ne traite plus que les documents GMAO : elle n'empêche plus la conversion des documents Digirisk de la même fiche.

## Testez les nouveautés maintenant

**Allez tester la fiche ticket et l'inventaire sur la démo : [https://demodoli.digirisk.com/](https://demodoli.digirisk.com/)**

## Comparaison des versions [1.2.1](https://github.com/Evarisk/gmao/compare/1.2.1...1.2.2) et 1.2.2

* [#52] [Inventaire] fix: l'import en masse des lots ne perd plus la première ligne de données [`780e639e`](https://github.com/Evarisk/gmao/commit/780e639e)
* [#104] [Ticket] fix: la conversion PDF de la fiche ticket ne traite que les documents GMAO [`eb60e5a3`](https://github.com/Evarisk/gmao/commit/eb60e5a3)
