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
 












