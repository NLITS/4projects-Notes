# 4projects Notes

Een **standalone HTML5 notitie-app** — zoals Trilium Notes, maar als één zelfstandig bestand.
Geen server, geen build, geen dependencies: alle data blijft lokaal in je browser (IndexedDB).

![Platform](https://img.shields.io/badge/platform-browser-blue)
![Storage](https://img.shields.io/badge/opslag-IndexedDB-green)
![Licentie](https://img.shields.io/badge/licentie-MIT-yellow)

## Features

- **Boomstructuur** — notities tot **5 niveaus** diep, met expand/collapse, drag & drop
  verplaatsen en sorteren, en een contextmenu (rechtermuisklik) voor nieuw/hernoemen/
  dupliceren/verwijderen
- **Rich text editor** — koppen (H1–H4), vet/cursief/onderstreept/doorstreept, inline code,
  codeblokken, markering, (genummerde) lijsten, inspringen, links, tabellen, scheidingslijnen,
  undo/redo
- **IndexedDB** — automatisch opslaan (600ms debounce), alles lokaal in de browser
- **Labels** — labels per notitie + filterchips in de zijbalk
- **Zoeken** — `Ctrl+F` doorzoekt titels én inhoud, met pad en snippet in de resultaten
- **Bijlagen** — bestanden aan notities koppelen (opgeslagen als Blob), openen/downloaden
  vanuit de notitie
- **Prullenbak** — soft delete met herstellen, definitief verwijderen en leegmaken
- **Dark & light theme** — toggle in de zijbalk, wordt onthouden
- **Export & import**
  - JSON: volledige backup incl. bijlagen (base64), met samenvoegen of vervangen bij import
  - Markdown: alle notities als één hierarchisch `.md`-bestand, of één notitie als `.md`
    via het contextmenu; `.md`-import maakt een nieuwe subnotitie
- **PWA** — installeerbaar als web app (offline beschikbaar via service worker)

## Gebruik

### Optie 1 — standalone bestand

Download `4projects-notes.html` en open het in Chrome, Edge of Firefox.
Werkt ook vanaf `file://`.

### Optie 2 — hosten & installeren (PWA)

Zet alle bestanden in één map op je webserver:

```
4projects-notes.html   ← de app
index.html          ← redirect naar de app
manifest.webmanifest
sw.js               ← service worker (offline)
icon-192.png
icon-512.png
icon-512-maskable.png
```

Open de URL in een moderne browser en kies **Installeren** in de adresbalk
(of via het browsermenu). De app draait daarna volledig offline.

> Let op: de service worker en dus offline-modus werken alleen via `http(s)`,
> niet via `file://`. De app zelf werkt wel vanaf `file://`.

## Sneltoetsen

| Toets | Actie |
|---|---|
| `Ctrl+S` | Opslaan |
| `Ctrl+F` | Zoeken in notities |
| `Alt+N` | Nieuwe subnotitie |
| `Ctrl+K` | Link invoegen (in editor) |
| `Tab` / `Shift+Tab` | Inspringen / uit-springen |
| `Ctrl+B/I/U` | Vet / cursief / onderstreept |
| `Esc` | Contextmenu sluiten |

## Datamodel

**Notities** (`notes` object store):

```js
{
  id, parentId,        // boom: parentId = null → hoofdniveau
  title, content,      // content = HTML
  labels: [],          // tag-strings
  order,               // volgorde onder broers/zussen
  trashed, trashedAt,  // prullenbak (soft delete)
  createdAt, updatedAt
}
```

**Bijlagen** (`attachments` object store): `{ id, noteId, name, type, size, data(Blob), createdAt }`

## Privacy

Alle data (notities, labels, bijlagen, prullenbak) blijft **lokaal in je browser**.
Er wordt niets naar een server gestuurd. Backup = JSON-export.

## Techniek

- Één HTML-bestand, vanilla JS, geen frameworks of CDN's
- Rich text via `contenteditable` + `document.execCommand`
- Eigen HTML↔Markdown converters (geen externe parser)
- IndexedDB schema v2 (`notes` + `attachments`), met `versionchange`-afhandeling
  voor tab-overschrijdende upgrades

## Licentie

MIT
