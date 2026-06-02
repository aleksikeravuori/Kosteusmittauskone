# Kosteusmittauspöytäkirja – asennusohje

Tämä on selainpohjainen kenttätyökalu (PWA) kosteusmittausten kirjaamiseen.
Se toimii puhelimella offline, tallentaa tiedot laitteelle ja tuottaa PDF-pöytäkirjan
sekä paikannuskaavion.

## Sisältö
- `index.html` – sovellus
- `manifest.json`, `sw.js` – PWA:n asennettavuus ja offline-toiminta
- `icon-192.png`, `icon-512.png` – sovelluksen kuvakkeet
- `vendor/` – PDF-kirjastot (toimivat offline, ei tarvitse nettiä)

---

## Vie GitHub Pagesiin (kertaluontoinen, ~15–30 min)

### 1. Luo GitHub-tili
Mene osoitteeseen https://github.com ja luo ilmainen tili (Sign up), jos sinulla ei vielä ole.

### 2. Luo uusi repositorio
- Klikkaa oikealta ylhäältä **+** → **New repository**
- **Repository name:** esim. `kosteusmittaus`
- Valitse **Public** (Pages ei toimi ilmaisella tilillä yksityisillä repoilla)
- Klikkaa **Create repository**

### 3. Lataa tiedostot
- Avaa juuri luotu repo
- Klikkaa **Add file** → **Upload files**
- Raahaa **kaikki tämän kansion tiedostot JA `vendor`-kansio** selaimeen
  (helpoiten: valitse koko sisältö ja raahaa kerralla – GitHub säilyttää kansiorakenteen)
- Klikkaa **Commit changes**

> Tärkeää: `vendor`-kansion on säilyttävä omana kansionaan. Jos GitHub ei säilytä sitä,
> luo se: Add file → Create new file → kirjoita nimeksi `vendor/jspdf.umd.min.js`,
> ja toista jokaiselle vendor-tiedostolle. (Helpompi tapa on raahata koko kansio kerralla.)

### 4. Kytke GitHub Pages päälle
- Repon yläreunasta **Settings** → vasemmalta **Pages**
- Kohdassa **Branch** valitse `main` ja kansioksi `/ (root)`
- Klikkaa **Save**
- Odota 1–2 minuuttia. Sivun yläreunaan ilmestyy osoite muotoa:
  `https://KÄYTTÄJÄNIMI.github.io/kosteusmittaus/`

### 5. Avaa puhelimessa ja asenna
- Avaa yllä oleva osoite puhelimen selaimessa (Chrome / Samsung Internet)
- Valikosta (⋮) **Lisää aloitusnäyttöön** / **Asenna sovellus**
- Sovellus ilmestyy kotinäytölle omalla kuvakkeella ja avautuu kuin natiivisovellus

### 6. Jaa kollegoille
Lähetä heille sama osoite. Jokainen asentaa sen samalla tavalla.
Jokaisen data on oman laitteen muistissa (ei jaettua tietokantaa).

---

## Päivittäminen myöhemmin
Kun haluat päivittää sovellusta: lataa muuttuneet tiedostot repoon (Upload files → Commit),
ja **nosta `sw.js`:n versionumeroa** (`kosteus-v1` → `kosteus-v2`), jotta puhelimet hakevat
uuden version välimuistin sijaan.

## Huomioita
- AI-lukemaa ei ole – lukemat kirjataan käsin näytöltä (kuva tallentuu todisteeksi).
- Data säilyy laitteella selaimen sulkeuduttua, mutta EI siirry laitteiden välillä eikä
  selaimen datan tyhjennys/sovelluksen poisto jälkeen. Vie PDF tärkeistä kohteista talteen.
- PDF-kirjastot ovat mukana paketissa (`vendor/`), joten PDF ja pohjakuvan PDF-tuki
  toimivat myös offline.
