# Café Madrid Leipzig – Website

Premium One-Page-Website für das **Café Madrid** – Tardeo Tapas Restaurant & Bar,
Klostergasse 3–5, 04109 Leipzig.

## Aufbau

- `index.html` – komplette One-Page-Website (Start, Restaurant, Tardeo, Speisekarte, Innenhof & Events, Kontakt)
- `css/style.css` – Design (Bordeauxrot, Safran-Gold, Creme; Cormorant Garamond + Jost)
- `js/main.js` – Navigation, Speisekarten-Tabs, Scroll-Animationen

Keine Build-Tools nötig – einfach `index.html` im Browser öffnen oder die Dateien
auf einen beliebigen Webspace legen.

## Speisekarte

Die Speisekarte ist als Tab-Ansicht direkt auf der Seite integriert
(Tapas · Variationen & Brot · Suppen & Salate · Hauptgerichte · Desserts · Getränke)
und ohne PDF-Download zugänglich.

**Hinweis:** Die Karte wurde aus öffentlich verfügbaren Quellen (u. a.
speisekarte.de, Restaurant Guru) rekonstruiert, da die bestehende Website
aus dieser Umgebung nicht direkt abrufbar war. Belegte Preise (z. B. Oliven 5,50 €,
Serrano-Schinken 7,90 €, Variación Andalucía 24,90 €) wurden übernommen, übrige
Preise sind plausible Platzhalter – **vor Veröffentlichung bitte mit der
aktuellen Karte des Restaurants abgleichen.**

## Anpassen

- Farben: CSS-Variablen am Anfang von `css/style.css` (`--rojo`, `--oro`, `--negro`, `--crema`)
- Speisekarte: Sektion `#speisekarte` in `index.html`
- Kontakt/Öffnungszeiten: Sektionen `#kontakt` und Footer
- Fotos: Die dekorativen Kacheln (`.tile-card`, `.patio-frame`) können 1:1 durch
  echte Restaurant-Fotos ersetzt werden.
