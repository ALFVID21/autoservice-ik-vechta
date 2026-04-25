# Source-Audit — Auto Service I.K.

**Lead-Slug:** auto-service-ik
**Erstellt:** 2026-04-25
**Site-Status:** modern (aber Baukasten-Lösung — Telekom Homepagedesigner / cm4all)

---

## Verifizierte Fakten

### Adresse & Kontakt

| Feld | Wert | Quelle(n) |
|------|------|-----------|
| Name | Auto Service I.K. | autoservice-ik.de + Innungsliste |
| Inhaber | Emirxan Korkmaz | Innungsliste Vechta („Autoservice I.K. Emirxan Korkmaz") |
| Adresse | Osloer Str. 15 | autoservice-ik.de + Innungsliste |
| PLZ / Ort | 49377 Vechta | autoservice-ik.de |
| Telefon | 04441 917443 | autoservice-ik.de + Innungsliste |
| Fax | 04441 917449 | Innungsliste Vechta |
| E-Mail | info@autoservice-ik.de | autoservice-ik.de |
| Privat-E-Mail | korkmaz.ilhan@gmx.de | Innungsliste Vechta |
| Öffnungszeiten | Mo–Fr 08:00–17:00 | autoservice-ik.de Footer |
| Innungs­mitglied | Ja, Innung Vechta | kfz-innung-vechta.de |

### Positioning (alle aus autoservice-ik.de)

- **Tagline:** „DIE PROFIS FÜR IHR AUTO & DIE ALTERNATIVE ZUR VERTRAGSWERKSTATT"
- „Wir lassen Sie nicht im Regen stehen."
- „Als modernes Dienstleistungsunternehmen steht guter Service für uns ganz oben"
- 3-Schritt-Prozess: Termin vereinbaren → Diagnose in der Werkstatt → Reparatur durchführen

### Leistungsspektrum (aus autoservice-ik.de Submenüs)

- Reparaturen
- TÜV & AU
- Reifenservice
- Auspuff-Service
- Bremsen-Service
- Umrüstungen (im Home-Text genannt)
- Diagnose (im 3-Schritt-Prozess genannt)

### Bewertungen / Social Proof

| Feld | Wert | Quelle |
|------|------|--------|
| Rating | nicht öffentlich aggregiert | — |
| werkstars.de | „Sehr gute Leistungen, uneingeschränkt empfehlenswert" | werkstars.de |

---

## Bilder

**Bilder auf bestehender Site (autoservice-ik.de):**
- Mehrere echte Werkstatt-Fotos (Korkmaz_Werkstatt__2.jpg, Korkmaz_Werkstatt__27.jpg, Korkmaz_Werkstatt__45.jpg)
- Plus zwei WhatsApp-Bilder (datiert 2023-06-02 und 2023-11-24)
- Bilder werden vom cm4all-CDN gehostet — Direkt-Fetch von Bots blockiert (403)

**In unserer Demo verwendet:**

| Datei | Verwendung | Hinweis |
|-------|-----------|---------|
| `https://www.autoservice-ik.de/.cm4all/.../Korkmaz_Werkstatt__2.jpg` (extern) | Hero-Visual | mit `onerror`-Fallback auf außen1.webp |
| `https://www.autoservice-ik.de/.cm4all/.../Korkmaz_Werkstatt__27.jpg` (extern) | Über-uns | mit `onerror`-Fallback auf Mechaniker1_masked.webp |
| `https://www.autoservice-ik.de/.cm4all/.../Korkmaz_Werkstatt__45.jpg` (extern) | Bento Reparatur | mit `onerror`-Fallback auf bremsen1.webp |
| hu1.webp | Bento TÜV/AU | Standard-Pool |
| reifen1.webp | Bento Reifen | Standard-Pool |

**Wichtig:** Browser-Anfragen werden vom cm4all-CDN möglicherweise anders behandelt als Bot-Anfragen. Beim Vercel-Deploy soll im Browser geprüft werden, ob die externen Bilder geladen werden. Falls nicht, fallen sie automatisch auf die Standard-Pool-Bilder zurück (via `onerror`-Handler).

---

## Annahmen (zu validieren)

| Annahme | Begründung | Risiko |
|---------|-----------|--------|
| „Inspektion" und „Klima­service" und „Batterie­service" auf Leistungsseite | Auf bestehender Site nicht explizit genannt — aber für freie Werkstatt mit der Tagline „Alternative zur Vertragswerkstatt" üblich | niedrig — leicht zu entfernen falls nicht angeboten |
| Geo-Koordinaten 52.7224, 8.2954 | aus Adresse Osloer Str. 15 49377 Vechta abgeleitet | niedrig |
| Akzentfarbe `#0446F1` (Default-Blau) | bestehende Site hat keine starke Markenfarbe | niedrig |
| „Werkstatt-Team" als Mehrzahl | Site nennt „erfahrenes Werkstatt-Team" — also mind. 2 Personen, genaue Anzahl unbekannt | niedrig |
| „Langjährige Erfahrung" (Headline) | Site verwendet diese Formulierung selbst, aber kein Gründungsjahr bekannt | niedrig |

---

## Pitch-Argumente (für Outreach-Phase)

1. **Größtes Pain Point:** Site hostet auf **Telekom Homepagedesigner / cm4all** — ein Baukasten-System. Das bedeutet:
   - Limitierter SEO-Spielraum (Telekom-Templates ranken schwächer als Bespoke-Sites)
   - Ladezeiten suboptimal (cm4all-Frontends laden langsam wegen viel JavaScript-Overhead)
   - Begrenzter Speicher und keine API-Anbindungen möglich
   - Kein Vendor-Lock-out: bei Telekom-Vertragsende wäre die Site weg
2. **Foto-Strategie als konkretes Argument:** Hauptbilder auf der Site sind WhatsApp-Schnappschüsse (datiert 2023-06-02 und 2023-11-24) — keine professionelle Werkstatt-Foto-Strategie. Das ist ein klarer Upgrade-Pfad.
3. **Sehr starker Slogan ungenutzt:** „**Alternative zur Vertragswerkstatt**" ist auf der bestehenden Site fast versteckt. Auf unserer Demo wird es Hero-Anker — und das ist die Kern-Differenzierung gegenüber Vechta-Vertragswerkstätten (Anders, Walkenhorst, Klöker, Eilers usw.).
4. **Konkretes Zugkraft-Argument:** Die Innungsmitgliedschaft wird auf der bestehenden Site nicht erwähnt — das ist ein verschenktes Vertrauenssignal.
5. **Score:** 67 (mittlere Priorität).

---

## Offene TODOs (für finale Site)

- [ ] Browser-Test: Werden die externen `Korkmaz_Werkstatt__*.jpg` Bilder vom cm4all-CDN auf einer Vercel-Domain geladen? (Falls nicht: Inhaber bittet uns, die Original-Bilder direkt zu übergeben)
- [ ] Foto von Emirxan Korkmaz für Über-uns-Bereich
- [ ] Gründungsjahr ermitteln („Seit vielen Jahren" ist unspezifisch)
- [ ] Anzahl Mitarbeiter verifizieren
- [ ] Spezialisierungen: „Umrüstungen" — auf welche Art? (LPG/CNG, Tuning, Behindertengerecht?)
- [ ] Akzentfarbe: gibt es eine Markenfarbe-Präferenz?
- [ ] Logo-Design: das aktuelle „I.K." als Mark könnte durch ein professionelleres Logo ersetzt werden
