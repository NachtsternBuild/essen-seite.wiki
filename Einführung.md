Dies ist ein kleines, aber feines Projekt, das mein Problem mit der Unübersichtlichkeit und Komplexität meines aktuellen Ernährungsplans lösen soll. Es ist lediglich ein Experiment mit TypeScript, Vite und React. Dazu kommt Pocketbase, das als Datenbank für das Ganze dienen wird.

### Struktur:
- [Status der Website](https://github.com/NachtsternBuild/essen-seite/wiki/Status-der-Website)
- [Navigation der Website](https://github.com/NachtsternBuild/essen-seite/wiki/Navigation)
- [Login](https://github.com/NachtsternBuild/essen-seite/wiki/Login)
- [Essensplanung](https://github.com/NachtsternBuild/essen-seite/wiki/Essensplanung)
- [Abrechnung](https://github.com/NachtsternBuild/essen-seite/wiki/Abrechnung)
- [Nutzerverwaltung](https://github.com/NachtsternBuild/essen-seite/wiki/Nutzerverwaltung)

### Nutzungskonzept
Die Nutzer sind Unterteilt in zwei Gruppen:
1. Aministratoren
2. Normale Nutzer

Zusätzlich gibt einen `Superuser` dieser sollte immer existieren unter dem Namen `root` 

#### Hinweis
Administratoren sollte es nur so viele geben, wie Leute sich um die Abrechnung und Planung tatsächlich kümmern
Andere Nutzer die nur bestellen dürfen diese Rechte **nicht** haben

#### Normale Nutzer 
- Ihre eigenen Bestellungen hinzufügen/ändern/entfernen für die Einzelnen Tage und Wochen

#### Administratoren
- Alle Rechte wie die Normalen Nutzer 
- Hinzufügen und Entfernen von Essen
- Löschen von Bestellungen anderer Nutzer
- Benutzerverwaltung d.h. neue Nutzer anlegen oder Löschen zusätzlich auch Administratoren anzulegen
- Wochenplanung zu beenden d.h. die nächste Woche kann geplant werden

#### Superuser
- Alle Rechte wie Administratoren
- Zurücksetzen von Passwörtern 
- Ändern der Berechtigungen von Nutzern (d.h. Nutzer zu Administrator/Administrator zu Nutzer)
- Löschen von Administratoren
- Einleitung von Wartungsarbeiten
- **Hinweise:**
   - Es gibt im System immer nur einen Superuser
   - Dieser sollte nur für Zwecke der Benutzerverwaltung verwendet werden
   - Wird niemals zur Bestellung oder bei der Essensplanung verwendet


 