## CP9 - Observations de resilience

### Etat initial (tous les services actifs)
- Shell: ok
- Header: ok
- Lobby: ok
- Catalog: ok
- Cart: ok

### Test 1 - Arret de Lobby (T2)
- Action: `Ctrl+C` dans le terminal Lobby
- Observation attendue: le Shell reste actif; les autres MFEs continuent de fonctionner.
- Observation completee: a verifier avec capture ecran.

### Test 2 - Relance de Lobby
- Action: relancer `npm start` dans Lobby
- Observation attendue: Lobby revient sans redemarrer les autres services.
- Observation completee: a verifier avec capture ecran.

### Test 3 - Arret de Catalog puis Cart
- Action: `Ctrl+C` dans Catalog, puis `Ctrl+C` dans Cart
- Observation attendue: Header et Shell restent fonctionnels; seul le MFE indisponible est impacte.
- Observation completee: a verifier avec capture ecran.

### Pourquoi le Shell continue de fonctionner quand un MFE est tue ?
Le Shell et chaque MFE tournent comme des applications webpack-dev-server separees (processus et ports distincts).  
Si un MFE tombe, seul son `remoteEntry.js` devient indisponible: les autres remotes deja charges ou encore accessibles continuent de marcher.  
Le Shell reste vivant car il ne depend pas d'un seul processus global.  
Avec des `ErrorBoundary` autour de chaque MFE, une erreur d'execution dans un remote est isolee a cette zone UI et ne fait pas crasher toute l'application.

### Captures a fournir sur Teams
- `01-tout-fonctionne.png`
- `02-lobby-off.png`
- `03-lobby-revenu.png`
- `04-catalog-off.png`
- `05-cart-off.png`
