# Bewegungslicht mit LD2410-Radar

Ein LD2410-Radarmodul an einem ESP mit ESPHome schaltet ein Schranklicht: an bei Bewegung, zwei Minuten nach der letzten Bewegung aus. Weil das Modul sehr kurze Impulse liefert, gleicht die Automation zusätzlich beim Start und alle fünf Minuten ab, damit das Licht nicht hängen bleibt. Anpassen musst du den Bewegungssensor des Moduls und das Licht. Hintergrund im Artikel [ESPHome 2026.11](https://schaltzuhause.de/esphome-2026-11).
