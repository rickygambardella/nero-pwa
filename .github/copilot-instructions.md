# Istruzioni per il repository

- Questa è una PWA statica senza framework né gestione dipendenze; usa HTML, CSS e JavaScript vanilla.
- Mantieni il sito in italiano e preserva la compatibilità mobile/PWA.
- Verifica i file modificati con `node --check app.js`, `node --check sw.js` e `python3 -m json.tool manifest.webmanifest`.
- Quando modifichi risorse utilizzate offline, aggiorna opportunamente la versione della cache in `sw.js`.
- Evita dipendenze nuove salvo richiesta esplicita.
- Non introdurre credenziali o dati sensibili nei file.
