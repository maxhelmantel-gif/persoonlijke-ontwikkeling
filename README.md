# Mijn ontwikkeling · interactieve eindreflectie

De persoonlijke eindreflectie van **Max Helmantel** (CEO/COO Kaires) voor de
**Minor Ondernemerschap**, vormgegeven als een interactieve kindertekening.

De normale staat van de pagina is canvas: beige papier, alles in potlood. Klik een
schets aan en hij kleurt in, want dat is de kleur die ik zelf zie. Hoe meer ik inkleur,
hoe meer mijn wereld in kleur verschijnt. Rechtsboven vink je per onderdeel de vijf
punten van het beoordelingsformulier af.

## De vijf onderdelen

1. Professionele ontwikkeling
2. Inzicht en inzetten van competenties
3. Bijdragen in de onderneming
4. Actief naar buiten treden
5. Risicobereidheid

## Bekijken

Open `index.html` in een browser, of lokaal:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Online zetten (GitHub Pages)

1. Push deze map naar een GitHub-repository.
2. Ga naar **Settings → Pages**.
3. Kies **Deploy from a branch**, branch `main`, map `/ (root)`.
4. Na een minuut staat de pagina op `https://<gebruikersnaam>.github.io/<repo>/`.

## Structuur

```
index.html        de hele pagina (HTML, CSS en JS in één bestand, GSAP via CDN)
assets/           schetsen, foto's, achtergrond en de gekoppelde PDF-bijlagen
```

Alle tekeningen zijn met de hand gemaakt door Max. De animaties gebruiken
[GSAP](https://gsap.com). De pagina werkt zonder build of dependencies.
