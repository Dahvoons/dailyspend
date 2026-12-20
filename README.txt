DailySpend – iPhone-anpassad privat utgiftslogg

Filer:
- index.html: själva appen
- manifest.webmanifest + ikoner: hemskärmsinstallation
- sw.js: offline-cache

Viktigt:
En iPhone-webbapp behöver normalt publiceras på en HTTPS-adress för att kunna läggas till på hemskärmen som PWA. Den behöver INTE publiceras i App Store. Lägg upp hela mappens innehåll på en statisk HTTPS-hosting. Öppna sedan adressen i Safari -> Dela -> Lägg till på hemskärmen.

Data sparas i localStorage i Safari/webbappen på den här enheten. Den synkas inte mellan enheter och kan försvinna om webbplatsdata rensas. Använd Exportera backup regelbundet.
