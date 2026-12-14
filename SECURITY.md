# Politique de sécurité — Portfolio Jérémy Cardoso

## Versions prises en charge

Seule la dernière version publiée sur la branche `main` (GitHub Pages) bénéficie de correctifs de sécurité.

| Branche | Prise en charge |
| --- | --- |
| `main` | Oui |

## Signaler une vulnérabilité

Si vous découvrez une faille de sécurité sur ce site (CSP, XSS, contenu externe ou workflow GitHub Actions), **ne créez pas d'issue publique**.

Utilisez le signalement privé GitHub :

1. Rendez-vous dans l'onglet **Security → Advisories** du dépôt.
2. Cliquez sur **Report a vulnerability** : [Signaler une vulnérabilité en privé](https://github.com/Striploos/portfolio-jeremy-cardoso/security/advisories/new).
3. Décrivez les étapes de reproduction et l'impact estimé.

### Délais de prise en charge
- Accusé de réception : sous **72 heures**.
- Évaluation et correction : sous **7 jours ouvrés**.

## Garanties de sécurité appliquées

- **Content-Security-Policy (CSP) stricte** dans `index.html` et `privacy.html` : aucun script externe CDN (`script-src 'self' 'unsafe-inline'`), `object-src 'none'`, `base-uri 'self'`, `form-action 'self'`.
- **Construction DOM sécurisée** : aucun `innerHTML` sur les données issues de l'API publique GitHub ; toutes les URLs externes sont filtrées par `safeExternalUrl()` (`https:` uniquement) et les liens sortants utilisent `rel="noopener noreferrer"`.
- **Zéro cookie non essentiel & zéro secret** : aucun traceur tiers, aucune clé d'API privée dans le dépôt.
- **Analyse continue** : pipeline CI Qualité & Sécurité (`quality.yml`), CodeQL v4 (`codeql.yml`) et Dependabot (`dependabot.yml`).
- **RGPD & mentions légales** : voir [privacy.html](privacy.html).
