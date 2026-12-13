# Dynamic N₂ Properties

Stoffdaten-Rechner für **Stickstoff** im Browser, ohne Installation und ohne Server.
*Nitrogen property calculator that runs entirely in the browser (German/English UI).*

**➜ Live:** `https://<dein-github-name>.github.io/<repo-name>/`

## Funktionen

- **Zustandspunkte:** zwei beliebige Größen aus T, p, ρ, h, s und Dampfgehalt x eingeben, der Rest wird berechnet.
- **Sättigungspunkte:** einen Wert (T, p oder eine Flüssigkeits-/Dampfgröße) eingeben und die Werte beider Phasen im Gleichgewicht erhalten.
- **T-s-Diagramm, live:** Nassdampfgebiet, Isobaren (0,8–300 bar) und Isenthalpen. Die Punkte erscheinen beim Tippen. Die Verbindungen zwischen den Punkten (isobar, isenthalp, isentrop, isotherm, isochor, linear) sind einstellbar und werden exakt mit der Zustandsgleichung gerechnet.
- **Tabellenkalkulation** im Aufbau der Tabelle „Betriebsbedingungen im Joule-Thomson-Verfahren“, mit Excel-ähnlichen Formeln und Stoffdatenfunktionen:
  - `=N2("H";"T";B1;"P";C1)` für Zustandsgrößen aus zwei Eingaben
  - `=N2SAT("T";"P";C4)` für Sättigungsgrößen
- Deutsch/Englisch, vier Darstellungen (hell, klassisch, dunkel, hoher Kontrast), CSV-Export.
- Einheiten: K, bar, kg/m³, kJ/kg, kJ/(kg K).

## Genauigkeit und Modelle

| Größe | Modell |
|---|---|
| Thermodynamik | Span, Lemmon, Jacobsen, Wagner & Yokozeki, *J. Phys. Chem. Ref. Data* 29 (2000) 1361 |
| Sättigung | Superancillary-Gleichungen (Chebyshev) zur obigen Zustandsgleichung |
| Viskosität | Huber, Perkins & Lemmon, *Int. J. Thermophys.* 45 (2024) 146 |
| Wärmeleitfähigkeit | Sotiriadou, Assael & Huber, *Int. J. Thermophys.* 46 (2025) 42 |

- **Bezugszustand:** Er entspricht dem Standard von REFPROP für Stickstoff (h = 8670 J/mol, s = 191,5 J/(mol K) für das ideale Gas bei 298,15 K und 101,325 kPa).
- **Geprüft:** Die Implementierung wurde gegen CoolProp 8.1 an über 1100 Zuständen mit allen Eingabekombinationen getestet. Die relative Abweichung liegt bei etwa 1e-12, bei den Transportgrößen bei etwa 1e-8.
- **Gültigkeitsbereich:** 63,151 K bis 2000 K, bis 22 000 bar.
- **Mehrdeutige Eingaben:** Manche Paare (z. B. T + h bei hohem Druck) haben mehrere Lösungen. Die Seite wählt dann die mit dem niedrigsten Druck bzw. der niedrigsten Temperatur und zeigt einen Hinweis an.

## Veröffentlichen auf GitHub Pages

1. Auf GitHub ein neues, **öffentliches** Repository anlegen (z. B. `dynamic-n2-properties`).
2. Die Dateien aus diesem Ordner hochladen („Add file → Upload files“): `index.html`, `README.md`, `LICENSE`, `LICENSE-fonts.txt`.
3. **Settings → Pages → Build and deployment:** Source „Deploy from a branch“, Branch `main`, Ordner `/ (root)` → Save.
4. Nach etwa einer Minute ist die Seite unter `https://<name>.github.io/<repo>/` erreichbar. Diesen Link oben im README eintragen.

## Datenschutz

Die Seite lädt nichts von fremden Servern. Die Schriften sind eingebettet, und Eingaben bleiben im `localStorage` des eigenen Browsers.
GitHub Pages selbst protokolliert beim Aufruf technisch bedingt die IP-Adresse (siehe GitHub-Datenschutzerklärung).

## Lizenz und Hinweise

- **Code:** MIT-Lizenz, siehe [`LICENSE`](LICENSE).
- **Koeffizienten:** aus [CoolProp](https://github.com/CoolProp/CoolProp), © 2012–2018 Ian H. Bell and other CoolProp developers, MIT-Lizenz. Der Hinweis steht in `LICENSE`.
- **Schriften:** Inter und Space Grotesk, SIL Open Font License 1.1, siehe [`LICENSE-fonts.txt`](LICENSE-fonts.txt).
- **Keine Verbindung zu NIST:** Dieses Projekt ist nicht mit dem National Institute of Standards and Technology (NIST) verbunden und wird von NIST nicht unterstützt. REFPROP ist ein Produkt des NIST. Der Name wird nur verwendet, um den Bezugszustand zu beschreiben.
- **Marken:** Microsoft und Excel sind Marken der Microsoft Corporation.
- **Keine Gewähr:** Privates studentisches Projekt für Lehrzwecke. Wichtige Werte bitte unabhängig prüfen.
