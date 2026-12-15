
| Emplacement | Mécanisme | Rôle | Occurrences de `window.location` |
|---|---|---|---:|
| `obm-navigation.js` | Import de `CLI_URL` depuis `obm-oauth.js` | Ouverture du popup OAuth ; gestion du fallback et vérification de l'origine des messages | 3 |
| `obm-oauth.js` | `window.OBM_CONFIG.callbackUrl` + `window.location.origin` | Construction de l'URL absolue du callback GitHub ; `CLI_URL` est construite de la même façon | 5 |
| `oauth/callback.md` | `new URL(returnUrl, window.location.origin)` | Retour à la page initiale ; `window.location.origin` sert aussi à sécuriser `postMessage` | 6 |
| `oauth/cli.md` | `new URL(returnUrl, window.location.origin)` | Retour à la page initiale en cas d'erreur | 4 |
| `_includes/menu.html` | Filtres Jekyll `relative_url` | Génération des liens de navigation | 0 |
| `_includes/config-meta.html` | Filtres Jekyll `relative_url` | Exposition des chemins du site dans des balises `<meta>` | 0 |
| `_includes/config.html` | Lecture des balises `<meta>` | Construction de `window.OBM_CONFIG`, consommé par les modules JavaScript | 0 |
| `locales.js` | `URLSearchParams`, `localStorage`, `window.location` | Gestion de la langue (`?lang=` et préférence mémorisée) | 2 |
| `geometry-editor.js` | `URLSearchParams(window.location.search)` | Activation du mode debug via `?debug=` | 1 |