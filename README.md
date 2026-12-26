# Notre Famille

Agenda partagé (PWA). **Page et données entièrement chiffrées** (AES-GCM 256, PBKDF2-SHA256 600 000 itérations) : aucun nom, téléphone, horaire, lieu ni date en clair dans ce dépôt public, messages d'enregistrement compris.

`node scripts/construire.mjs` fabrique `index.html`, `sw.js` et `app.enc.bin` depuis la source privée, hors du dépôt. Ne pas modifier ces fichiers à la main.
