# Pacchetto PWA — PlantOps MES · Rekogest 2 (CSS)

Questo pacchetto contiene i file pronti per pubblicare e installare **PlantOps MES · Rekogest 2** come Progressive Web App (PWA) su smartphone (Android / iOS) e PC.

## Contenuto del pacchetto
- `index.html`: applicazione gestionale completa per la linea **Rekogest 2** (Dashboard & Sinottico 6 aree, Turni & Presenze con regimi `4T (6h)` / `3T (8h)` e modifica nominativi, Produzione & Controllo Qualità `Tomra 63B`, Registro Fermi con 16 causali e calcolo durate anche oltre la mezzanotte, Export CSV).
- `manifest.json`: configurazione PWA (`display: standalone`, icona, tema, lingua italiana).
- `sw.js`: Service Worker per il caching delle risorse principali dell'app.
- `icon-192.png` e `icon-512.png`: icone dell'applicazione.

## Come pubblicarlo e installarlo
1. Carica **tutti i file** della cartella (mantenendo gli stessi nomi) su un hosting statico HTTPS gratuito (es. **GitHub Pages**, **Netlify** o **Cloudflare Pages**).
2. Apri l'indirizzo `https://...` dal browser:
   - **Android (Chrome):** tocca il menu in alto a destra (`⋮`) → **Installa app** oppure **Aggiungi a schermata Home**.
   - **iPhone / iPad (Safari):** tocca il pulsante **Condividi** → **Aggiungi alla schermata Home**.
   - **PC (Chrome / Edge):** clicca sull'icona di installazione nella barra degli indirizzi.

## Nota sul salvataggio dati
In questa versione autonoma PWA i dati vengono salvati localmente nel browser (`localStorage`) con esportazione CSV. Quando vorrai abilitare la condivisione multi-utente tra più dispositivi o operatori con database remoto, si potrà collegare un backend/database cloud (es. Firebase o Supabase).
