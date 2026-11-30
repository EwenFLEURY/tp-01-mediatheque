## MED-101 

- Il y a 20 tests unitaires et d'intégration.
- Les tests d'intégration sont sous src/test/java/fr/tilleuls/mediatheque.
- Sur les 20 test unitaires 3 sont en erreurs car on est le Lundi (celui en erreur est lié au fait que jois sur Linux) :
[ERROR] Failures: 
[ERROR]   ServiceEmpruntTest.un_dvd_est_emprunte_pour_une_semaine:40 expected: <2026-12-07> but was: <2026-12-08>
[ERROR]   ServiceEmpruntTest.un_livre_est_emprunte_pour_trois_semaines:26 expected: <2026-12-21> but was: <2026-12-22>
[ERROR]   ServiceEmpruntTest.une_bd_est_empruntee_pour_deux_semaines:33 expected: <2026-12-14> but was: <2026-12-15>
[ERROR] Errors: 
[ERROR]   GrilleTarifaireTest.charge_la_grille_officielle_depuis_le_fichier_de_configuration:16 » IllegalState Configuration introuvable dans le classpath : /penalites.properties
[INFO] 
[ERROR] Tests run: 17, Failures: 3, Errors: 1, Skipped: 0

## MED-102

Il faut renommer le fichier penalites.properties en Penalites.properties pour corriger le problème d'erreur des pipelines.
 
## MED-103

Les tests échouchaientt les lundi et dimanche parce que la méthode premierJourDOuverture() fait en sorte qu'on ne puisse rendre un livre le Dimanche ou le Lundi (car la médiathèque est fermée) et du coup décale à mardi le jour de rendu du livre.

| L'emprunt a lieu le… | Date de retour calculée par le service | Date attendue par le test | Vert ou rouge ? |
|---|---|---|---|
| jeudi 26 novembre 2026 | jeudi 17 décembre 2026 | jeudi 17 décembre 2026 | Vert |
| lundi 23 novembre 2026 | mardi 15 décembre 2026 | lundi 14 décembre 2026 | Rouge |
 
## MED-104

On test avec une vrai base de données PostgreSQL pour se rapprocher au maximum possible des vrai conditions de production.
Si la variable MEDIATHEQUE_DB_URL n'existe pas alors tout les test d'intégration seront skip.





