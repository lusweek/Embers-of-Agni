# Vilda Flammor – ny hemsida (underlag för bygget)

Det här är den färdiga designen för **vildaflammor.se**, exporterad som vanliga statiska HTML-filer.
Varje sida fungerar fristående: öppna `index.html` i en webbläsare och klicka runt.

**Två sätt att gå vidare:**

1. **Lägga ut som den är.** Mappen är en fungerande statisk sajt. Ladda upp hela mappen till t.ex. Cloudflare Pages (där vildaflammor.se ligger i dag). `_redirects` och `404.html` fungerar direkt där.
2. **Bygga om i kod.** Bygg om till t.ex. Astro med **exakt samma utseende, texter, bilder och beteenden**. Behandla HTML-filerna som facit.

Uppdaterad 2026-12-05.

---

## Mappstruktur

```
vildaflammor/
├── index.html … 404.html    17 sidor (se tabellen nedan)
├── installningar.js         ENDA filen som behöver ändras för att koppla formulär och Instagram
├── bilder/                  foton (webp, två storlekar), video, logga, favicons
│   └── dela/                delningsbilder (jpg) för sociala medier
├── stil/
│   ├── site.css             gemensam stilmall (identisk med <style> i varje sida)
│   ├── fonter.css           @font-face för typsnitten
│   └── fonter/              typsnitten som filer (inget hämtas från Google)
├── _redirects               vidarekopplingar (Cloudflare Pages-format)
├── sitemap.xml, robots.txt
└── README.md                den här filen
```

## Sidor

| Fil | URL | Tema | Innehåll |
|---|---|---|---|
| index.html | / | Mörkt | Startsida: hero-video, alla shower ("Passar för"), mingel & prova på, företag, Skapande skola, bildremsa, Vanliga frågor |
| signaturshowen.html | /signaturshowen | Mörkt | Huvudakten, med eller utan pyroteknik. Yta ca 10 × 10 m |
| gnistan.html | /gnistan | Mörkt | Kortare show, 8 min, 2 artister |
| soloshowen.html | /soloshowen | Mörkt | En artist |
| grand-final.html | /grand-final | **Silver** | Kort och intensiv show med pyroteknik |
| att-overvinna-radsla.html | /att-overvinna-radsla | Mörkt | 25 min föreställning, 4 artister, i samarbete med Kompani Error. Yta 10 × 10 m (fast) |
| styltmingel.html | /styltmingel | Mörkt | Styltor, jonglering, rockring |
| eldmingel.html | /eldmingel | Mörkt | Eld när gästerna anländer |
| prova-pa-flowarts.html | /prova-pa-flowarts | Mörkt | Aktivitet där gästerna får prova |
| for-foretag.html | /for-foretag | **Silver** | "Företagsdagen" – valbara inslag under en dag |
| skapande-skola.html | /skapande-skola | **Ljust** | Skapande skola, med priser |
| om-oss.html | /om-oss | Mörkt | "Om Vilda Flammor", artisterna |
| bibliotek.html | /bibliotek | Mörkt | "Tidigare shower": bildkarusell, galleri med lightbox, Instagram |
| info-innan-bokning.html | /info-innan-bokning | Mörkt | Praktisk info, ytor per show |
| boka.html | /boka | Mörkt | Bokningsformulär (Web3Forms) |
| integritetspolicy.html | /integritetspolicy | Mörkt | GDPR |
| 404.html | – | Mörkt | Sidan finns inte |

Länkarna mellan sidorna i exporten pekar på `.html`-filer. I en riktig sajt ska adresserna vara utan `.html` enligt URL-kolumnen.

**Meny:** Eldshower ▾ (Signaturshowen, Gnistan, Soloshowen, Grand final, Att övervinna rädsla) · Mingel & prova på ▾ (Styltmingel, Eldmingel, Prova på flowarts – rubriken länkar till /styltmingel) · För företag · Skapande skola · Om oss · Tidigare shower · knappen "Boka show".

- Dropdown stängs efter klick på en länk.
- Under 1024 px: hamburgare. Panelen glider in från höger, full höjd under menyraden. Den är kompakt så att "Boka show" längst ner syns utan att scrolla på en vanlig telefon. Menyn stängs efter klick, och `pageshow` återställer läget när man går bakåt.
- I mobilmenyn markeras aktuell sida, men inte dropdown-rubrikerna.

## Designsystem

- **Typsnitt:** *Source Serif 4* (rubriker h1–h3), *Work Sans* (brödtext), *Bebas Neue* (små etiketter). Alla ligger som filer i `stil/fonter/` (SIL Open Font License).
- **Färger:** bakgrund `#0e0c0b` / `#161311` (enfärgat, inga bakgrundsbilder), text `#f5eee3`, guld `#ffc94a`, knappar med gradient orange→guld.
- **Silvertema** (`.silver`, Grand final och För företag): kall, mörkblå bakgrund och silverdetaljer. Knapparna är fortfarande guld/orange.
- **Ljust tema** (`.theme-light`, bara Skapande skola): krämvitt med petrol `#1d3433`.
- `<head>` har `color-scheme: dark`, `theme-color #0e0c0b` och en inline mörk bakgrund, så att det inte blixtrar vitt mellan sidorna.
- Små hörnradier. Avgränsare: tunn guldlinje (`.hero-divider`).

## Hero (alla sidor)

- Menyn + heron = **95 % av skärmhöjden** (`svh`) på både dator och mobil. Se blocket "Meny + hero = 95 %" i site.css (`--navh: 77px`, 81 px under 1024 px).
- Ingen brödtext i heron. Ingressen ligger i `<section class="page-intro">` direkt under, vänsterställd, max 760 px.
- **Samma avstånd** mellan hero → ingress → guldlinje → nästa sektion (`--gap-intro`, 40–72 px).
- **Brödsmulan** (`.breadcrumb.bc-over`) är en liten mörk etikett högst upp till vänster i heron på alla sidor som har en.
- **hero-split** (bild bredvid text): på dator ligger bilden till höger och texten är centrerad vertikalt. Upp till 880 px blir bilden bakgrund bakom texten, med texten vänsterställd längst ner.
- **hero-wide** (För företag, Grand final): på mobil fyller bilden höjden ovanför texten, utan tomrum.
- Startsidan har en bakgrundsvideo (`bilder/hero-video.mp4`, 25 s) med en poster-bild.
- Det äldre CSS:et för bakgrundsbilder (`.bg-eld`, `.bg-rok` m.fl.) är överkört av de enfärgade bakgrunderna och kan städas bort vid ombyggnaden. De animerade gnistorna (`.sparkfield`) används fortfarande.

## Beteenden att återskapa

All JS ligger inline längst ner i varje sida.

- **Laddningsindikator:** en liten guldring på mörk bakgrund medan sidan laddar och vid klick på interna länkar (`#vf-loader`). Den döljs vid `load`, men senast 1,2 s efter `DOMContentLoaded`.
- Meny, dropdowns och mobilmeny (se ovan).
- Bildremsa på startsidan: scrollar oändligt (120 s per varv, pausar inte vid hover) och öppnar en lightbox.
- Tidigare shower: hero-karusell (`.bib-hero`), galleri med lightbox och fotokredit.
- Vanliga frågor: `<details name="faq">`, bara en öppen åt gången.
- **Boka:** intressen i grupper (`details.pick-group`). Valda visas som borttagbara chips. "?" på varje val öppnar en modal med bild, kredit och text. Formuläret skickas via Web3Forms (se Koppla).
- Knappar som kopierar e-post och telefon.

## Fotokrediteringar (måste följa med)

Alla fotografer krediteras på bilden (`.photo-credit`) och i lightboxen. På mobil är krediteringen liten och tar max 45 % av bildens bredd.

| Fotograf | Bilder | Länk |
|---|---|---|
| Helena Erngård | `omoss-hero`, `n-klimax`, `n-gnistan`, `n-solo`, `h-*` | linkedin.com/in/helenaerngard |
| Henrik Andersson | `b-alta13`, `n-radsla`, `styltmingel` – **hans bilder får inte redigeras alls** | instagram.com/henrikandersson |
| Madelene Westberg | `b-westberg`, `n-signatur3` | instagram.com/madelenewestberg |
| Henrik Jensen | `n-lisen` | (ingen länk än) |

Samma foto ska inte användas på två ställen.

## Regler för innehållet

- Bas i **Göteborg**. Uppdrag i södra Sverige, hela Skåne, upp till Stockholm. Påstå inte tidigare shower på platser där de inte har uppträtt.
- Inga priser på sajten, utom Skapande skola (ex moms).
- Lova inga svarstider ("vi hör av oss inom kort" är ok).
- Företag: valbara inslag, inte "vi tar hand om hela dagen".
- Showerna är färdiga verk. Specialbyggda shower nämns bara som "på förfrågan".

## Koppla formulär och Instagram

Allt ställs in i **installningar.js**:

- **`formularNyckel`** (tom i dag – formuläret skickar inget förrän den är ifylld): registrera bokningsadressen på web3forms.com och klistra in nyckeln. Varje förfrågan kommer då som ett mejl. Svarar ni på mejlet går svaret direkt till kunden.
- **`bilagor`**: `false` på gratisplanen. Bilagor kräver Web3Forms Pro, och då max en fil på 5 MB.
- **`instagramFlode`**: JSON-flöde från behold.so (inloggad som @vildaflammor). Tomt = platshållarbilderna visas.

## SEO, GDPR och vidarekopplingar

- Varje sida har titel, beskrivning, delningsbild (`bilder/dela/`) och kanonisk adress. Startsidan har strukturerad företagsdata (Vilda Flammor AB, org.nr 559588-9907, telefon, Instagram).
- `sitemap.xml` och `robots.txt` i roten. Skicka in `https://vildaflammor.se/sitemap.xml` i Google Search Console.
- `_redirects` skickar gamla adresser vidare (`/workshops` → `/skapande-skola`, `/eldshow` → `/#shower`, `/festens-klimax` → `/grand-final`, `/eldshow/X` → `/X`).
- Typsnitten ligger lokalt, så inga besökar-IP skickas till Google.
- Bilderna finns i två storlekar: full och `-1200` (via `srcset`).

## Kvar att göra

- Lägg in Web3Forms-nyckeln och skicka ett testformulär.
- Fotografkredit saknas för Boka-heron (`b-lm105`, möjligen LifebyM) och Jonas porträtt (`n-jonas`).
- Jens ska in i teamet (ett kort per artist).
- Karta eller lista över kommuner i upptagningsområdet.

---

### Förslag på första instruktion till Claude Code

> Läs README.md. Bygg om sajten i den här mappen som en Astro-sajt med exakt samma utseende och beteenden som HTML-filerna. Bryt ut meny, sidfot, hero-varianter, artistkort, showkort och laddningsindikatorn till komponenter. Använd stil/site.css som grund och städa bort överkörda regler. Lägg bilderna och typsnitten i public/. Adresserna ska vara utan .html enligt tabellen. Behåll alla fotokrediteringar. Jämför sida för sida mot originalfilerna i både dator- och mobilbredd när du är klar. Sajten ska kunna läggas ut på Cloudflare Pages.
