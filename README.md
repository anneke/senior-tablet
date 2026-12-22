# thuis.json voor Seniortab

Dit bestand bepaalt wat er op de tablet staat. Koppel het in de app via **Beheer → Koppeling met thuis.json** (typ `gebruikersnaam/repo`, of het volledige https-adres).

## Hoe het werkt (spiegelen)

- Elk onderdeel dat in het bestand staat (`home`, `news`, `radio`, `podcasts`, `webcams`, `wishes`, `books`) **vervangt** de ingebouwde lijst. Iets toevoegen = het verschijnt; iets weghalen = het verdwijnt.
- Een onderdeel dat helemaal ontbreekt, houdt de ingebouwde lijst.
- De tablet haalt het bestand op bij het starten, elke 6 uur, en als u in Beheer op **Nu ophalen** tikt.
- Geen internet of een fout in het bestand? Dan blijft de laatste goede versie staan.
- **Ontkoppelen** zet de ingebouwde inhoud terug.

## Onderdelen

| Onderdeel | Wat | Velden |
|---|---|---|
| `home` | Knoppen op het startscherm, altijd op alfabet | `{"screen":"messages"}` voor een vast scherm (`messages`, `books`, `news`, `games`, `radio`, `wishes`, `pet`, `webcams`), of `name`, `icon`, `color` met `url` (website), `video` of `playlist` (YouTube) |
| `news` | Nieuwsrubrieken | `id`, `name`, `rss`, `source`, `allow` |
| `radio` | Radiozenders | `name`, `subtitle`, `stream`, `website`, `color` |
| `podcasts` | Podcasts onder Radio | `id`, `name`, `subtitle`, `rss`, `color`, `series` (true = oudste eerst) |
| `webcams` | Groepen met knoppen | `title`, `color`, `items` (zelfde velden als een home-knop) |
| `wishes` | Wensen | `id`, `name`, `icon` |
| `books` | Boeken | `{"id":"dik-trom"}` voor een ingebouwd boek, of `id`, `title`, `author`, `epub` (link naar EPUB zonder DRM) |

YouTube-links mogen altijd in de ingebouwde browser; voor andere sites die doorlinken kunt u extra domeinen opgeven met `allow`.

## Nooit in dit bestand

Het bestand is openbaar. Zet er dus nooit in: achternamen, adressen, wachtwoorden, Delta Chat-gegevens of sleutels.

`thuis.schema.json` controleert of het bestand klopt (veel editors, zoals VS Code, doen dat automatisch).
