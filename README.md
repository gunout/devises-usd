<div align="center">

# 💱 Devises USD — Chronologie & Conversion

**Référentiel interactif du dollar américain face aux monnaies mondiales · Chronologie d'apparition · 140+ devises**

[![Démo](https://img.shields.io/badge/Démo-gunout.github.io%2Fdevises--usd-000091?style=for-the-badge)](https://gunout.github.io/devises-usd/)
[![Licence MIT](https://img.shields.io/badge/Licence-MIT-E1000F?style=for-the-badge)](LICENSE)
[![GitHub Pages](https://img.shields.io/github/deployments/gunout/devises-usd/github-pages?label=Pages&style=for-the-badge&color=16a34a)](https://github.com/gunout/devises-usd/deployments)
[![Dernier commit](https://img.shields.io/github/last-commit/gunout/devises-usd?style=for-the-badge&color=1212ff)](https://github.com/gunout/devises-usd/commits/main)
[![Taille repo](https://img.shields.io/github/repo-size/gunout/devises-usd?style=for-the-badge)](https://github.com/gunout/devises-usd)
[![Issues](https://img.shields.io/github/issues/gunout/devises-usd?style=for-the-badge&color=E1000F)](https://github.com/gunout/devises-usd/issues)
[![Stars](https://img.shields.io/github/stars/gunout/devises-usd?style=for-the-badge&color=f59e0b)](https://github.com/gunout/devises-usd/stargazers)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/fr/docs/Web/JavaScript)
[![Sans dépendances](https://img.shields.io/badge/Dépendances-0-16a34a?style=flat-square)](package.json)
[![Responsive](https://img.shields.io/badge/Responsive-Oui-000091?style=flat-square)](index.html)
[![Sources](https://img.shields.io/badge/Sources-Fed%20%2F%20FMI%20%2F%20BIS%20%2F%20BCE-000091?style=flat-square)](https://www.federalreserve.gov/)

</div>

---

## Sommaire

- [Présentation](#présentation)
- [Fonctionnalités](#fonctionnalités)
- [Démo](#démo)
- [Architecture](#architecture)
- [Technologies](#technologies)
- [Installation locale](#installation-locale)
- [Personnalisation](#personnalisation)
- [Contribution](#contribution)
- [Signaler un bug](#signaler-un-bug)
- [Licence](#licence)
- [Remerciements](#remerciements)

---

## Présentation

**Devises USD — Chronologie & Conversion** est une page web **statique** (100 % front-end) qui rassemble plus de 140 monnaies mondiales face au dollar américain dans une interface unique et interactive.

Le projet agrège les taux de référence de sources officielles (**Fed**, **FMI**, **BIS**, **BCE**, **banques centrales**, **AllRatesToday**, **Wise**) pour offrir une vision claire et structurée de la conversion `1 USD ≈` ainsi que de la **chronologie d'apparition** de chaque monnaie moderne.

Aucune clé API, aucun backend, aucun tracking. Tout tourne dans le navigateur.

Le projet combine :

- un **tableau de bord complet** des 140+ monnaies mondiales avec taux `1 USD ≈`
- une **chronologie d'apparition** de chaque monnaie (année approximative de la version moderne)
- une **frise chronologique cliquable** en 6 ères (Avant 1900 → 2011-aujourd'hui)
- une **recherche instantanée** par nom, code ISO ou année
- un **tri multi-critères** (chronologie ↑/↓, nom A→Z / Z→A, code ISO)

---

## Fonctionnalités

### Référentiel des monnaies

- Vue d'ensemble des 140+ monnaies mondiales
- Taux `1 USD ≈` pour chaque devise avec code ISO (EUR, GBP, JPY, CNY, etc.)
- Source et date de référence pour chaque taux
- Badge d'année d'apparition par monnaie (pastille bleue)
- Taux manquants grisés en italique (`—`)

### Chronologie & frise interactive

- **Frise chronologique cliquable** en 6 segments : Avant 1900, 1900–1945, 1946–1970, 1971–1990, 1991–2010, 2011-aujourd'hui
- Chaque segment affiche le **nombre de monnaies** de l'ère
- Un clic filtre le tableau sur l'ère, un second clic annule
- Regroupement automatique par ère quand le tri chronologique est actif
- Lignes de section bleues avec compteur de monnaies par ère

### Interface

- Design épuré et responsive (mobile / tablette / desktop)
- Bandeau tricolore et bloc Marianne (charte République française)
- Navigation par barre d'outils : recherche, tri, réinitialisation
- Horloge UTC et compteur de monnaies affichées

---

## Démo

**https://gunout.github.io/devises-usd/**

---

## Architecture

- `index.html` : page unique (HTML + CSS + JS intégrés)
- `LICENSE` : licence MIT
- `README.md` : documentation du projet

---

## Technologies

- **HTML5 / CSS3 / JavaScript** : zéro framework, zéro build, zéro dépendance
- **Fed** : séries G.5 (taux de change)
- **FMI** : valeurs de référence internationales
- **BIS** : Banque des règlements internationaux
- **BCE** : Banque centrale européenne
- **GitHub Pages** : hébergement statique gratuit

---

## Installation locale

    git clone https://github.com/gunout/devises-usd.git
    cd devises-usd
    python3 -m http.server 8000

Puis ouvrir **http://localhost:8000**

**Important** : ne pas ouvrir `index.html` directement en `file://` — certains navigateurs bloquent les `fetch()` par CORS.

---

## Personnalisation

| Paramètre | Fichier | Description |
|---|---|---|
| `CURRENCIES` | index.html | Tableau des monnaies (nom, code ISO, année, taux, source) |
| `ERAS` | index.html | Définition des 6 ères chronologiques (min, max, label) |
| `sortMode` | index.html | Tri par défaut (`asc`, `desc`, `az`, `za`, `code`) |
| `eraFilter` | index.html | Filtre d'ère actif (`null` par défaut) |
| `searchTerm` | index.html | Terme de recherche initial |

---

## Contribution

Les contributions sont les bienvenues.

1. Fork le projet
2. Créer une branche : `git checkout -b feat/ma-fonctionnalite`
3. Commiter : `git commit -m "feat: ajout de ma fonctionnalité"`
4. Pousser : `git push origin feat/ma-fonctionnalite`
5. Ouvrir une Pull Request

### Convention de commits

- `feat` : nouvelle fonctionnalité
- `fix` : correction de bug
- `docs` : documentation
- `style` : formatage
- `refactor` : refactorisation
- `chore` : maintenance
- `ci` : intégration continue

---

## Signaler un bug

Ouvrir une issue : **https://github.com/gunout/devises-usd/issues**

Merci de préciser :

- Navigateur et version
- Système d'exploitation
- Étapes pour reproduire
- Message d'erreur (console F12)
- Capture d'écran si possible

---

## Licence

Ce projet est sous licence **MIT**. Voir le fichier [LICENSE](LICENSE) pour plus de détails.

---

## Remerciements

- **Federal Reserve** : séries G.5 (taux de change)
- **FMI** : valeurs de référence internationales
- **BIS** : Banque des règlements internationaux
- **BCE** : Banque centrale européenne
- **Communauté open source**

---

<div align="center">

**Liberté · Égalité · Fraternité**

République Française — Ministère de l'Économie, des Finances et de la Souveraineté industrielle et numérique

**© 2025 · RECHERCHES FINANCIÈRES · gunout**

</div>

---

<div align="center">

### 🇫🇷 Gunout · 2026

![Made in France](https://img.shields.io/badge/Made_in-France-002395?style=flat-square&labelColor=FFFFFF&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA5MDAgNjAwIj48cmVjdCB3aWR0aD0iOTAwIiBoZWlnaHQ9IjYwMCIgZmlsbD0iIzAwMjM5NSIvPjxyZWN0IHdpZHRoPSI5MDAiIGhlaWdodD0iNDAwIiB5PSIxMDAiIGZpbGw9IiNmZmYiLz48cmVjdCB3aWR0aD0iOTAwIiBoZWlnaHQ9IjIwMCIgeT0iNDAwIiBmaWxsPSIjZWQyOTM5Ii8+PC9zdmc+)
![GitHub](https://img.shields.io/badge/GitHub-gunout-181717?style=flat-square&logo=github&logoColor=white)
![Year](https://img.shields.io/badge/2026-ED2939?style=flat-square&labelColor=FFFFFF)

<sub>© 2026 <strong>Gunout</strong> — Tous droits réservés.</sub>

</div>
