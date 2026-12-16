# klarkasse-pins

Öffentliche Pin-Bilder und Upload-CSVs für [Klarkasse](https://www.etsy.com/shop/KlarkasseShop) auf Pinterest.
Wird automatisch aus dem privaten Repo `Smabian/klarkasse` (`ops/pinterest/`) befüllt. Bitte nichts Vertrauliches ablegen.

- `pins/` – Pin-Bilder (1000 × 1500 px)
- `batches/` – CSV je Wochenstapel für den Pinterest-Massen-Upload
- `posted.csv` – welche Pins wann geplant sind
- `index.html` + `shop/` – Verkaufsseite für die Digistore24-Pakete (https://shop.wenzel-digital.com/, identische Kopie unter /shop/ für Digistore24, Canonical auf die Startseite). Wird mit `kanaele/digistore24/landingpage/fill.py` aus dem privaten Repo erzeugt, nicht hier von Hand ändern.
- `ratgeber/`, `sitemap.xml`, `robots.txt` – Ratgeber-Artikel für Google (https://shop.wenzel-digital.com/ratgeber/). Werden mit `ops/ratgeber/build.py` aus dem privaten Repo erzeugt, nicht hier von Hand ändern.
