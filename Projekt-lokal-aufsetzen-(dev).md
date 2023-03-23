1. Github repository auf Basis der Vorlage anlegen, mit Name `domain.tld`
2. Git repository in VS Code clonen
5. `ddev config`: domain.tld
6. `colima start`
7. `ddev start`
9. `ddev ssh`
10. `php craft setup`
11. Daten aus Schritt ddev status verwenden. Site URL ist die ddev web URL.
12. Site language üblicherweise de-CH
13. Admin login `xxx-admin` mit xxx = Kundenkürzel
14. Craft Pro aktivieren (Testversion)
15. Plugins installieren
    - Password Policy: Alle Schalter an, Minimum 20 Zeichen
    - AsyncQueue