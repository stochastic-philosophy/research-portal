# Stochastic Philosophy — Tutkimusportaali (`research-portal`)

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Tutkimusportaali-38bdf8)](https://stochastic-philosophy.github.io/research-portal/)
[![Languages: FI / EN](https://img.shields.io/badge/Languages-FI%20%2F%20EN-818cf8)](https://stochastic-philosophy.github.io/research-portal/?lang=en)
[![Code License: MIT](https://img.shields.io/badge/Code%20License-MIT-yellow.svg)](LICENSE)
[![Content License: CC BY 4.0](https://img.shields.io/badge/Content%20License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Kaksikielinen (FI/EN) keskitetty lähtösivu ja koneluettava hakemisto teoreettisen fysiikan ja matematiikan avoimille tutkimusarkistoille ja AI-muisteille.

> **In English:** Central bilingual (FI/EN) landing page and machine-readable entry point for independent, AI-assisted exploratory research archives in theoretical physics and mathematics. Each linked project maintains its own structured research log, interactive decision tree, state snapshot (`CURRENT_STATE.md`), and public GitHub repository.

---

## Julkaistu portaali ja koneluettava hakemisto

- **Tutkimusportaali (FI):** [https://stochastic-philosophy.github.io/research-portal/](https://stochastic-philosophy.github.io/research-portal/)
- **Research Portal (EN):** [https://stochastic-philosophy.github.io/research-portal/?lang=en](https://stochastic-philosophy.github.io/research-portal/?lang=en)
- **Koottu AI-hakemisto (`llms.txt`):** [llms.txt](https://stochastic-philosophy.github.io/research-portal/llms.txt)
- **Koneluettava projektimetadata (`projects.json`):** [memory/projects.json](https://stochastic-philosophy.github.io/research-portal/memory/projects.json)

---

## Aktiiviset tutkimusprojektit

| Projekti | Tutkimuskohde | Tutkimusarkisto | Koneluettava muisti & työkalut | Repositorio |
| :--- | :--- | :--- | :--- | :--- |
| **Aritmeettinen tensorigeometria (Minkowski)**<br>(`atg-minkowski`) | Euklidisen aritmeettisen tensorigeometrian (ATG) yleistettävyys indefiniittiin Minkowskin metriikkaan, hyperbolinen Crofton-geometria, `add_dsum` ja preflat-spektri. | [Avaa arkisto](https://stochastic-philosophy.github.io/atg-minkowski/) | [CURRENT_STATE.md](https://stochastic-philosophy.github.io/atg-minkowski/memory/CURRENT_STATE.md) · [Päätöspuu](https://stochastic-philosophy.github.io/atg-minkowski/tree.html) · [Lähteet](https://stochastic-philosophy.github.io/atg-minkowski/sources.html) · [llms.txt](https://stochastic-philosophy.github.io/atg-minkowski/llms.txt) | [GitHub](https://github.com/stochastic-philosophy/atg-minkowski) |
| **Kvanttigravitaatio**<br>(`qg-holonomy`) | Holonomia → kaarevuus → 4D Regge -lasku, suljetut 4D-kompleksit, S⁴-verifiointi, 21D-itsesimilaarisuus ja numeeriset Colab-verifioinnit. | [Avaa arkisto](https://stochastic-philosophy.github.io/qg-holonomy/) | [CURRENT_STATE.md](https://stochastic-philosophy.github.io/qg-holonomy/memory/CURRENT_STATE.md) · [Päätöspuu](https://stochastic-philosophy.github.io/qg-holonomy/tree.html) · [llms.txt](https://stochastic-philosophy.github.io/qg-holonomy/llms.txt) | [GitHub](https://github.com/stochastic-philosophy/qg-holonomy) |

---

## Arkkitehtuuri ja päivitysputki

Portaali kokoaa erilliset tutkimusrepositoriot yhtenäiseksi kokonaisuudeksi:

1. **Keskitetty konfiguraatio ja kaksikielisyys:** Projektikuvaukset (`projects.json`) ja menetelmätekstit (`about_fi.md`, `about_en.md`) käännetään staattiseksi, FI/EN-kielenvaihtajalla varustetuksi GitHub Pages -sivustoksi (`?lang=fi` / `?lang=en`).
2. **Automaattiset live-tilastot:** Julkaisuputki hakee rakennusvaiheessa kunkin alaprojektin julkaistusta `memory/index.json`-tiedostosta ajantasaiset määrät (tutkimusmerkinnät, Colab-työkirjat, arkistoidut lähteet ja viimeisin päivityspäivä) ja tallentaa ne portaalin `docs/memory/projects.json`-tiedostoon sekä koottuun `docs/llms.txt`-hakemistoon.
3. **Yhtenäinen navigaatio ja ulkoasu:** Kaikki alaprojektisivustot jakavat saman tumman glassmorphism-käyttöliittymän ja linkittyvät yläpalkista suoraan takaisin portaaliin (`← Portaali`).

---

## Repositorion rakenne

```text
.
├── docs/                      # GitHub Pages -julkaisukansio
│   ├── index.html             # Kaksikielinen (FI/EN) etusivu, projektikortit ja menetelmäosio
│   ├── llms.txt               # Koottu hakemisto kielimalleille kaikista projekteista
│   ├── favicon.ico            # Sivuston kuvake
│   ├── assets/                # Tyylitiedosto ja avatar-kuvake
│   │   ├── style.css
│   │   └── favicon.png
│   └── memory/                # Koneluettava portaalimetadata
│       └── projects.json      # Projektien linkit, kuvaukset ja live-tilastot JSON-muodossa
├── LICENSE                    # MIT-lisenssi ohjelmistokoodille
└── README.md
```

---

## Episteeminen status ja työskentelytapa

- Portaalin kautta julkaistavat arkistot ovat itsenäisiä, tutkivia työmuisteja (*exploratory research logs*), joita edistetään ihmisen, kielimallien (DeepSeek, Gemini) ja laskennallisten työkalujen (Google Colab / Python) yhteistyönä.
- Aineisto ei ole vertaisarvioitu julkaisu. Kirjallisuudesta ja vakiintuneesta teoriasta poimitut tulokset pyritään erottamaan selkeästi omista hypoteeseista, spekulatiivisista konstruktioista ja kokeellisista laskuista.
- Tutkimuslokeissa ja päätöspuissa säilytetään avoimesti myös **hylätyt ehdokkaat, kumotut välitulokset ja avoimet paluupisteet**, jotta päättelyketju pysyy läpinäkyvänä, jäljitettävänä ja falsifioitavana.

---

## Viittaaminen (Citation)

Jos viittaat tähän tutkimusportaaliin kokonaisuutena, voit käyttää esimerkiksi seuraavaa muotoa:

> Arvilommi, L. (2026). *Stochastic Philosophy — Tutkimusportaali / Research Portal* (`research-portal`). GitHub. https://github.com/stochastic-philosophy/research-portal

Yksittäisten tutkimusprojektien viittausohjeet löytyvät kunkin alaprojektin omasta `README.md`-tiedostosta.

---

## Lisenssit (Dual Licensing)

Tämä repositorio käyttää samaa kaksoislisensointia kuin linkitetyt tutkimusarkistot, jotta sekä portaalin lähdekoodin että sen tekstisisällön jatkokäyttö olisi selkeää:

### 1. Ohjelmistokoodi — MIT License
Kaikki repositorion ohjelmistokoodi — mukaan lukien sivuston HTML-, CSS- ja JavaScript-toteutus (`docs/assets/style.css`, `docs/index.html`-rakenne ja kielenvaihtoskripti) sekä mahdolliset julkaisuskriptit — on lisensoitu **MIT-lisenssillä**. Katso tarkemmat ehdot tiedostosta [`LICENSE`](LICENSE).

### 2. Tekstisisältö, kuvaukset ja dokumentaatio — CC BY 4.0
Portaalin alkuperäinen tekstisisältö, menetelmäkuvaukset, projektiesittelyt ja hakemistodokumentaatio (`README.md`, `docs/llms.txt`, `docs/memory/projects.json`) on lisensoitu kansainvälisellä **[Creative Commons Nimeä 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)** -lisenssillä.

[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)

Voit vapaasti:
- **Jakaa** — kopioida ja levittää aineistoa missä tahansa välineessä ja muodossa.
- **Muunnella** — remiksata, muokata ja luoda uutta aineiston pohjalta missä tahansa tarkoituksessa, myös kaupallisesti.

Seuraavin ehdoin:
- **Nimeä (Attribution)** — Sinun on mainittava tekijä (*Lauri Arvilommi*), lisättävä linkki lisenssiin ja ilmoitettava, jos olet tehnyt muutoksia.

### 3. Alaprojektit ja kolmannen osapuolen viitemateriaali
Kukin linkitetty tutkimusrepositorio (`atg-minkowski`, `qg-holonomy`) sisältää oman lisenssidokumentaationsa. Alaprojektien lähdeluetteloihin arkistoidut ulkopuoliset otsikot, hakukatkelmat ja bibliografiset metatiedot kuuluvat niiden alkuperäisille tekijöille ja julkaisijoille.
