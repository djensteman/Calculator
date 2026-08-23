# Huishoudboekje

Een persoonlijk huishoudboekje: bijhouden van inkomsten/uitgaven per maand,
salaris, sparen en een spaardoel. Alles wordt opgeslagen in de browser van je
telefoon (localStorage) — geen account, geen server, geen kosten.

## Wat is er veranderd (fix voor het witte scherm)

De vorige versie vertaalde de code live in je browser (via een externe
"Babel"-bibliotheek). Op sommige telefoons/netwerken faalde die stap stil,
met een wit scherm als gevolg. Deze versie is vooraf al helemaal
klaargemaakt — de browser hoeft niets meer te vertalen, alleen nog te tonen.
Dat is sneller én betrouwbaarder.

## 1. Zet dit op GitHub Pages (gratis)

1. Maak op [github.com](https://github.com) een nieuwe **public** repository, bv. `huishoudboekje`.
2. Upload deze bestanden **los, naar de hoofdmap (root) van de repository** — niet in een submap:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
3. Ga naar **Settings → Pages**.
4. Kies bij "Branch" `main` en map `/ (root)` → **Save**.
5. Na ongeveer 1 minuut staat je site live op:
   `https://JOUW-GEBRUIKERSNAAM.github.io/huishoudboekje/`

**Belangrijk:** als je de bestanden als een gezipte map of hele folder
uploadt, komt alles vaak in een submap terecht (bv.
`huishoudboekje/huishoudboekje-site/index.html`). Dan werkt de link niet.
Sleep de losse bestanden zelf naar de upload-pagina, niet een mapje eromheen.

## 2. Controleren dat het goed staat

Open in je browser:
`https://JOUW-GEBRUIKERSNAAM.github.io/huishoudboekje/manifest.json`
Zie je JSON-tekst verschijnen? Dan staan de bestanden goed. Zie je een
404-foutpagina van GitHub? Dan staan de bestanden niet op de root — check
de mapstructuur in je repository (tab "Code").

## 3. Toevoegen aan je beginscherm

**iPhone (Safari):**
Open de link → deelknop (vierkant met pijl omhoog) → **"Zet op beginscherm"**.

**Android (Chrome):**
Open de link → menu (⋮) rechtsboven → **"App installeren"** of **"Toevoegen aan startscherm"**.

## 4. Als het nu nog steeds wit blijft

Dat wijst dan bijna zeker op een van deze twee dingen:
- De bestanden staan niet direct op de root van de repository (zie stap 2 hierboven).
- Er zit een browsercache van de oude, kapotte versie in de weg — sluit het
  tabblad volledig, of verwijder de site opnieuw van je beginscherm en voeg
  hem opnieuw toe nadat je de nieuwe bestanden hebt geüpload.

Werkt het dan nog niet? Open de site op een computer, druk op **F12**
(ontwikkelaarstools) → tab **Console**, en stuur me de rode foutmelding die
daar verschijnt — dan zoek ik het gericht voor je uit.

## 5. Belangrijk over je data

Je gegevens staan lokaal opgeslagen **op het apparaat en in de browser**
waarmee je de app opent:
- Toegevoegd aan je beginscherm → blijft daar bewaard, ook na herstarten.
- Wil je dezelfde gegevens op je laptop én je telefoon? Dat kan **niet**
  automatisch — elk apparaat/browser heeft zijn eigen lokale opslag.
- Cache/website-data wissen in je browserinstellingen verwijdert ook je boekingen.

Wil je dit later wél laten synchroniseren tussen apparaten, dan is een
gratis back-end nodig (bv. Supabase of Firebase) — laat het weten, dan bouw
ik dat erbij.
