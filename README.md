# Misfit Company – Guild HQ

Een statische, responsive guildwiki voor GitHub Pages.

## Publiceren via GitHub Pages
1. Maak op GitHub een **public** repository aan, bijvoorbeeld `misfit-company-guild-hq`.
2. Upload alle bestanden en mappen uit deze map naar de root van de repository.
3. Ga naar **Settings → Pages**.
4. Kies bij **Build and deployment**: `Deploy from a branch`.
5. Selecteer branch `main` en folder `/ (root)`, en klik **Save**.
6. Na de GitHub Pages-deploy verschijnt de publieke website-URL in Settings → Pages.

De website is volledig statisch en vereist geen buildstap, database of betaalde hosting. De broncode van een GitHub Pages-site op GitHub Free moet in een publieke repository staan. De website is publiek toegankelijk; plaats hier geen vertrouwelijke interne informatie.

## Aanpassen
- Pagina's zijn gewone HTML-bestanden.
- Styling staat in `assets/style.css`.
- Mobiele navigatie en actieve menu-items staan in `assets/site.js`.
- Vervang later de voorbeeld-/sfeervisual in `.hero` en `.page-hero` in `assets/style.css` door eigen guild artwork indien gewenst.
