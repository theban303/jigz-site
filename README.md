# Site vitrine jigz.fr

Un seul fichier (`index.html`), sans JavaScript, sans cookies, polices hébergées sur le site.

```
index.html          la page
CNAME               domaine personnalisé pour GitHub Pages (jigz.fr)
images/             logo, symbole (favicon) et photos
fonts/              Montserrat (licence OFL, voir fonts/OFL.txt)
```

## Remplacer les photos

Les fichiers `images/mobilier-01.jpg` … `atelier-02.jpg` sont des images provisoires.
Remplace-les par tes photos **avec le même nom** (ou change le `src` dans `index.html`).

- Format conseillé : JPEG, 1600 px de large environ, 200 à 400 Ko.
- La photo est recadrée automatiquement dans la forme : garde le sujet au centre.
- Mets à jour le texte `alt` de chaque image (description de la photo).

## Ajouter ou retirer une réalisation

Chaque réalisation est un bloc `<article class="realisation forme-…">` :
copie-colle un bloc existant et change l'image, le titre et les textes.
L'alternance gauche/droite est automatique.

Trois formes possibles, reprises des pièces du logo :
- `forme-chene` : la pièce brun clair (pan coupé en haut à droite)
- `forme-beton` : le rond gris
- `forme-noyer` : la pièce haute brun foncé (pan coupé en haut à gauche)

## À compléter avant la mise en ligne

Cherche les `[` dans `index.html` : textes entre crochets à remplacer,
plus le **capital social** et la **ville du greffe (RCS)** dans les mentions légales.

## Mise en ligne sur GitHub Pages

1. Crée un dépôt GitHub public (par ex. `jigz-site`) et pousse ces fichiers à la racine.
2. Dépôt → Settings → Pages → Source : *Deploy from a branch*, branche `main`, dossier `/ (root)`.
3. Custom domain : `jigz.fr` (le fichier `CNAME` le fait déjà).
4. Chez Scaleway, zone DNS `jigz.fr`, ajoute :

| Type | Nom | Valeur |
|---|---|---|
| A | *(vide)* | 185.199.108.153 |
| A | *(vide)* | 185.199.109.153 |
| A | *(vide)* | 185.199.110.153 |
| A | *(vide)* | 185.199.111.153 |
| AAAA | *(vide)* | 2606:50c0:8000::153 |
| AAAA | *(vide)* | 2606:50c0:8001::153 |
| AAAA | *(vide)* | 2606:50c0:8002::153 |
| AAAA | *(vide)* | 2606:50c0:8003::153 |
| CNAME | www | `<ton-identifiant-github>.github.io.` (avec le point final) |

   Ne touche pas aux MX, TXT (SPF, DKIM, DMARC, vérification Google) : le site et les mails sont indépendants.

5. Quand GitHub indique le domaine vérifié (quelques minutes à quelques heures), coche **Enforce HTTPS**.
6. Recommandé : Settings (du compte GitHub) → Pages → *Verified domains* → vérifie jigz.fr (un TXT de plus), pour que personne d'autre ne puisse l'utiliser sur GitHub.

## Rediriger atelierjigz.fr

GitHub Pages n'accepte qu'un domaine par dépôt. Crée un second petit dépôt contenant :
- `CNAME` : `atelierjigz.fr`
- `index.html` : `<meta http-equiv="refresh" content="0; url=https://jigz.fr/"><link rel="canonical" href="https://jigz.fr/">`

et les mêmes records A / AAAA dans la zone `atelierjigz.fr`.

## Après la mise en ligne

- Vérifie `https://jigz.fr` et `https://www.jigz.fr`.
- Remets le lien `jigz.fr` dans les signatures mail, puis refais un test sur mail-tester.com.
