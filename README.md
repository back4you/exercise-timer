# Exercise-Timer

Intervall-Timer für Übungen mit Baserow-Backend.

- Tagesplan: pro Kategorie eine Übung, Wochen-Rotation (am längsten nicht gemachte zuerst, nie dieselbe wie gestern)
- Rotation wird geräteübergreifend über das Datumsfeld "Zuletzt gemacht" in Baserow gespeichert
- Timer mit Start/Pause, der sich die Stelle merkt (auch für kurze Pausen-Chunks über den Tag)
- Übungen direkt in der App anlegen, bearbeiten und löschen (POST/PATCH/DELETE in Baserow)
- Übungen liegen komplett in Baserow (Felder: Übung, Kategorie, Runden, Übung sek, Pause sek, Pro Bein, Zuletzt gemacht)
- Baserow-Token bleibt nur lokal im Browser (Einstellungen der App)

Für GitHub Pages: Repo-Settings → Pages → Branch main, Ordner /root.
