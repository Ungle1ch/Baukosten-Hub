# 🏠 Baukosten Hub v4 – Gesamt-Kostenübersicht + Anhänge (PWA)

Progressive Web App (Windows 11 Desktop + Android) für Fertighaus-Baukosten:
Gesamtkosten, wer was gezahlt hat, offene/geplante Posten, Budget vs. Ist,
Finanzierungsquellen (Darlehen/KfW/Eigenkapital) und 50/50-Ausgleich als
kleine Info-Kachel. Backend: Google Sheets + Google Apps Script. Frontend:
reines HTML5/Vanilla-JS/Tailwind (CDN), Chart.js, Lucide Icons – Zero-Build.

## 📁 Dateien

| Datei | Zweck |
|---|---|
| `Code.gs` | GAS-Backend v4: header-basierte Migration, Blatt `Finanzierung`, Anhänge in Drive (`uploadAttachment`/`deleteAttachment`), Aktionen `updatePayment`, `markPaid`, `saveFinancing`, `restoreBackup` |
| `index.html` | App-Shell v4: 4 Tabs + Menü-Seiten, FAB-Speed-Dial, Zahlungs-Modal (Details-Fold, Anhänge, sticky Footer), Anhänge-Modal |
| `app.js` | Logik v4: KPIs, 6 Auswertungen, Filter+Sortierung, Bearbeiten, Undo-Löschen, Duplizieren, Anhänge-Upload (Bilder komprimiert), Backup v4 |
| `manifest.json` | PWA-Manifest |
| `sw.js` | Service Worker **v5** (eigene Dateien network-first, CDN cache-first) |
| `icon.*` | App-Icons (SVG + PNG 192/512/maskable) |

## 🗄️ Datenmodell

**Blatt `Zahlungen`** (neue Spalten hinten angehängt, bestehende bleiben):
`ID, Datum, Titel, Gewerk, Betrag, Gezahlt_Von, Aufteilung, Notiz, Tags, Firma, Status, Faellig_Am, Quelle_ID, Anhaenge`
- `Anhaenge`: JSON-Array `[{driveId, name, mimeType, size, url}]` – Dateien liegen in Google Drive (Ordner **„Baukosten-Hub/Anhänge“**, Freigabe „jeder mit dem Link“). Max. 20 Anhänge, max. 10 MB pro Datei (Bilder/PDF). Beim Löschen eines Eintrags landen dessen Dateien im Drive-Papierkorb.
- `Status`: `bezahlt` | `offen` | `geplant` (leer/alt = `bezahlt`)
- `Datum` = Zahlungsdatum (bei offen/geplant leer oder Rechnungsdatum)
- `Faellig_Am`: ISO-Datum, v. a. für offen/geplant
- `Quelle_ID`: Verweis auf `Finanzierung.ID`
- `Gezahlt_Von`: Name A, Name B, **`Beide`** (= von beiden gemeinsam, z. B. Gemeinschaftskonto → wird in der Ausgleichsrechnung je zur Hälfte A und B zugerechnet) oder leer. Hinweis: „Beide" nicht als Personenname verwenden.

**Blatt `Budget_Planung`:** `Gewerk, Geplantes_Budget`
- Die App pflegt nur **eine Zeile `Gewerk = „Gesamtbudget“`** – das eine Gesamtbudget des Bauvorhabens. Ältere pro-Gewerk-Zeilen (0 €) bleiben im Blatt erhalten, werden aber ignoriert (Übersicht/Auswertungen zeigen nur Ist-Beträge je Gewerk; „Rest-Budget“ = Gesamtbudget − Ist gesamt).

**Blatt `Finanzierung`:** `ID, Quelle, Typ (Eigenkapital|Darlehen|KfW|Förderung|Sonstiges), Rahmen, Notiz`
- Abgerufen = Σ bezahlte Zahlungen mit dieser Quelle · Verplant = Σ offen+geplant · Verfügbar = Rahmen − Abgerufen

## 🔄 Migration nach dem Update (wichtig!)

1. **Neu deployen:** Apps Script → neuer `Code.gs` → **„Bereitstellen → Bereitstellungen verwalten → ✏️ → neue Version"**.
2. **Einmalig `setup()` ausführen** (Editor: Funktions-Dropdown → `setup` → Ausführen, oder Sheet-Menü „🏠 Baukosten Hub → Tabellen initialisieren / migrieren").
   - `setup()` ist **idempotent**: ergänzt fehlende Spalten hinten an (v4: **`Anhaenge`**), legt `Finanzierung` an, legt den Drive-Ordner **„Baukosten-Hub/Anhänge“** an, löscht/verschiebt **nichts**.
   - Beim ersten Lauf mit Drive-Zugriff einmal die **Drive-Berechtigung** erlauben.
   - Spaltenzugriff läuft ab v3 über **Header-Namen**, nicht über feste Indizes.
   - Altdaten ohne `Status` gelten als `bezahlt`; leere `Anhaenge`-Zellen = keine Anhänge.
3. Token unchanged: Menü „🏠 Baukosten Hub → Access-Token festlegen".

## 🔌 API (alle Aufrufe mit Token)

| Aufruf | Body / Query | Antwort |
|---|---|---|
| `GET /exec` | `?token=…` | `{ ok, payments[], budget[], financing[], serverTime }` |
| `POST` | `{action:"ping", token}` | `{ ok, pong }` |
| `POST` | `{action:"addPayment", token, payment:{…}}` | `{ ok, payment }` |
| `POST` | `{action:"updatePayment", token, id, payment:{…}}` | `{ ok, payment }` |
| `POST` | `{action:"markPaid", token, id, datum?, gezahltVon?}` | `{ ok, payment }` (Status=bezahlt, Datum=heute/angegeben) |
| `POST` | `{action:"deletePayment", token, id}` | `{ ok, deleted }` |
| `POST` | `{action:"saveBudget", token, budget[]}` | `{ ok, saved }` |
| `POST` | `{action:"saveFinancing", token, financing[]}` | `{ ok, saved }` |
| `POST` | `{action:"restoreBackup", token, payments[], budget[], financing?[]}` | `{ ok, restored }` – ersetzt ALLE Daten; **financing optional** (alte v2-Backups funktionieren) |
| `POST` | `{action:"uploadAttachment", token, paymentId, name, mimeType, dataBase64}` | `{ ok, attachment:{driveId,name,mimeType,size,url} }` – Datei → Drive, wird in `Anhaenge` der Zahlung eingetragen |
| `POST` | `{action:"deleteAttachment", token, paymentId, driveId}` | `{ ok, deleted:{remaining} }` – Datei → Drive-Papierkorb, Verknüpfung entfernt |

Fehler: `{ ok:false, code, error }` (401 = Token-Problem). CORS: POSTs als
`text/plain;charset=utf-8` (kein Preflight).

## 🧭 App-Struktur v4

- **Tabs:** Übersicht · Zahlungen · Offen/Geplant · Auswertungen (+ FAB-Speed-Dial überall)
- **FAB (Speed-Dial):** „+“ klappt auf → **Neue Zahlung** oder **📷 Rechnung fotografieren** (Kamera, Foto hängt am neuen Eintrag)
- **Menü (☰):** Budget-Planung (ein Gesamtbudget-Feld, keine Aufteilung pro Gewerk) · Finanzierung · Backup & Restore · Setup · Theme
- **Übersicht:** KPIs (Bezahlt / Offen+Geplant inkl. überfällig / Budget / Rest) · Gewerke-Fortschritt (Klick filtert) · Wer hat gezahlt (Balken) · 50/50-Kachel (Klick = Detail-Modal, nur bezahlte Posten) · nächste 5 Fälligkeiten · letzte 5 Zahlungen
- **Zahlungen:** Filter-Chips (Status, Gewerk, Person, Firma, Quelle, Tags) + Suche + **Sortierung** (Datum/Betrag/Titel) + Summenzeile; Karten mit Stift (bearbeiten), Paperclip (Anhänge), Bezahlt-Haken, Löschen (**Undo-Toast** statt confirm)
- **Offen/Geplant:** Suche + zwei Abschnitte, Sortierung nach Fälligkeit, überfällig rot / ≤7 Tage orange, „Als bezahlt markieren" (Datum+Person), Paperclip für Anhänge
- **Zahlungs-Modal:** Pflichtfelder (Titel, Betrag, Gewerk, Status, Datum/Fällig) oben, **Details aufklappbar**, **Anhänge-Bereich** (Dateien wählen / Foto / Drag & Drop, Thumbnails, max. 10 MB, Bilder auto-komprimiert), **sticky Footer** mit Speichern / Duplizieren / Löschen; Escape schließt
- **Anhänge:** Upload nach Drive (Bilder vorab verkleinert auf max. 1600 px / JPEG 82 %), Paperclip auf Karten öffnet Vorschau-Modal (Bilder inline, PDF in Drive), Schnell-Upload direkt aus dem Modal, Löschen → Drive-Papierkorb
- **Auswertungen:** Ist je Gewerk (bezahlt/offen+geplant) · Kostenverlauf (Balken + kumuliert + gestrichelte Gesamtbudget-Linie) · Personenanteile (Donut + gestapelt je Gewerk) · Top 10 + Tags · Nach Firma · Finanzierung (Balken + Tabelle); Zeitraumfilter (Gesamt / Jahr / 3 Monate)
- **Backup:** JSON v4 inkl. `financing` und `Anhaenge`-Metadaten (`baukosten-backup_YYYY-MM-DD.json`) – Drive-Dateien bleiben über die Drive-ID erhalten

## 🚀 Deployment

1. **Apps Script:** `Code.gs` in bestehendes Projekt kopieren → `setup()` ausführen (Autorisierung) → Access-Token setzen → **neue Version deployen** (Zugriff: „Jeder").
2. **GitHub Pages:** Dateien ins Repo-Root pushen (Branch `main`), Settings → Pages → Deploy from branch. Live: `https://ungle1ch.github.io/Baukosten-Hub/`
3. **App:** URL öffnen → Setup (URL + Token + Namen) → installieren (Android: „App installieren"; Windows 11: Adressleiste → Install-Symbol).

## 🛠️ Troubleshooting

- `code:401` → Token falsch/nicht gesetzt → Menü „Access-Token festlegen", neue Version deployen, PWA-Setup aktualisieren.
- `Exception: Der Bereich muss mindestens 1 Zeile enthalten` → alte Code-Version; v3 hat `getLastRow() < 2`-Guards überall (auch `Finanzierung`).
- Upload-Fehler „Nicht unterstützter Dateityp“ / „Datei zu groß“ → nur Bilder (image/*) und PDF, max. 10 MB (Bilder werden in der App vorab komprimiert).
- Upload-Fehler „Access denied: DriveApp“ → Drive-Berechtigung erteilen: `setup()` im Script-Editor einmal ausführen und autorisieren.
- Anhänge werden nicht angezeigt? → Datei-Freigabe „jeder mit dem Link“ wird beim Upload automatisch gesetzt; Vorschau-Bilder laden über `drive.google.com/thumbnail`.
- Alte Daten verschwunden? → `setup()` ist idempotent; Restore nur über „Backup wiederherstellen" (überschreibt alles, mit Confirm).
- SW-Cache: v5 lädt `index.html`/`app.js` network-first → nach Push reicht Neuladen (`Strg+F5`).
