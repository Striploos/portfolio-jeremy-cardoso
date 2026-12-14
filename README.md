# Portfolio — Jérémy Cardoso

Portfolio personnel de **Jérémy Cardoso**, étudiant en 2<sup>e</sup> année de BUT Informatique à l'IUT de Bordeaux (Gradignan), en recherche de stage en développement pour **janvier–février 2027**.

<p>
  <a href="https://striploos.github.io/portfolio-jeremy-cardoso/">Ouvrir le portfolio</a> ·
  <a href="https://github.com/Striploos">GitHub</a> ·
  <a href="https://gitlab-ce.iut.u-bordeaux.fr/jecardoso">GitLab</a> ·
  <a href="privacy.html">Confidentialité &amp; RGPD</a>
</p>

---

## Principes de design & qualité appliqués

Construit selon la même charte éditoriale et les mêmes exigences de qualité que [NojiFlow](https://github.com/Striploos/nojiflow) :

- **Direction éditoriale & 8 thèmes clair/sombre** : palette neutre nette (`#FFFFFF` / `#622013` en clair, `#14110E` / `#E3A08F` en sombre) avec nuances *Original*, *Papier*, *Calme* et *Contraste*, typographie sans-serif système / Inter + JetBrains Mono, initialisation immédiate anti-flash (zéro FOUC).
- **Clavier mécanique 3D interactif** : filtrage en direct des projets par technologie (Java, C#, JS, Python, SQL, Linux) et accès rapide aux profils GitHub, GitLab et LinkedIn.
- **Micro-interactions & géométrie soignée** : rayons concentriques (`R_interne = max(R_externe / 2, R_externe - bordure - padding)`), animations `nf-mask-reveal` / `nf-stagger` (`30 ms`), feedback tactile `nf-press`, skeletons de chargement pour la synchro GitHub, respect strict de `prefers-reduced-motion`.
- **Adaptatif du mobile (320 px) à l'Ultra-Wide (21:9 / 32:9)** : zéro défilement horizontal (`overflow-x: clip`), zones tactiles `>= 44×44 px`, safe-areas iOS/Android, mise en page progressive jusqu'à `2400 px+` et feuille de style `@media print`.
- **UX & Accessibilité** : lien *Aller au contenu*, barre de progression au scroll, raccourci recherche `/`, modales unifiées accessibles (Escape + retour de focus), accordéon FAQ natif `<details>`, bouton *Remonter en haut* et contact rapide avec copie d'e-mail animée.
- **SEO, RGPD & Sécurité** : CSP stricte sans script CDN externe, `referrer-policy`, métadonnées Open Graph / Twitter / JSON-LD, `robots.txt`, `sitemap.xml`, `privacy.html` (0 cookie non essentiel), CI Qualité & CodeQL v4.

---

## Architecture du dépôt

```text
.
├── index.html                  # Site portfolio (HTML/CSS/JS autonome, zéro dépendance)
├── privacy.html                # Politique de confidentialité & mentions légales (RGPD)
├── favicon.svg                 # Icône vectorielle éditoriale
├── manifest.webmanifest        # Manifeste Web / PWA
├── robots.txt                  # Directives d'indexation
├── sitemap.xml                 # Plan du site SEO
├── SECURITY.md                 # Politique de sécurité
├── LICENSE                     # Licence MIT
└── .github/
    ├── CODEOWNERS
    ├── dependabot.yml
    ├── PULL_REQUEST_TEMPLATE.md
    ├── ISSUE_TEMPLATE/
    └── workflows/
        ├── quality.yml         # Vérification syntaxe JS, CSP, SEO, liens & YAML
        └── codeql.yml          # Analyse statique de sécurité CodeQL v4
```

---

## Prévisualisation locale

Aucune étape de build ni dépendance npm n'est nécessaire :

```bash
python3 -m http.server 8080
```

Ouvrez ensuite `http://127.0.0.1:8080`.
