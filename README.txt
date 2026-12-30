RickyOne — aggiornamento 2

Aggiornamenti inclusi:
- Nome RickyOne e icona R1.
- Accento azzurro e navigazione flottante inferiore con effetto blur.
- Titoli con stile pixel/monospace; testo normale invariato.
- Routine divisa in Abitudini e Progressi; pulsante + per aggiungere.
- Suggerimento giornaliero da outfit salvati.
- Agenda settimanale con selezione giorno, creazione, modifica ed eliminazione eventi.
- Armadio con stagioni ed esclusione capi dal randomizzatore.
- Wishlist con aggiunta rapida e link prodotto.
- Backup JSON esportabile e ripristinabile; salvataggio locale automatico.
- Statistiche aggregate, per abitudine e serie consecutive.

AGGIORNAMENTO SU GITHUB
1. Apri il repository pubblico ricky.../nero-pwa.
2. Sostituisci i file esistenti con quelli di questa cartella, nella root del repository. Non caricare la cartella RickyOne come sottocartella.
3. Mantieni i nomi dei file esattamente uguali. Il file sw.js aggiornato usa la cache rickyone-v2 per forzare l'aggiornamento dell'interfaccia.
4. Attendi che GitHub Actions termini la pubblicazione.
5. Chiudi completamente la vecchia app RickyOne/NERO e riaprila. Se iOS continua a mostrare la vecchia versione, apri il sito in Safari, ricarica e poi riapri l'app dalla Home.

DATI ESISTENTI
La versione continua a usare la chiave localStorage "nero-data", quindi le abitudini, gli eventi, i capi, gli outfit e la wishlist già presenti dovrebbero restare disponibili sullo stesso browser/dispositivo. Prima di aggiornare, se possibile esporta comunque un backup dalla vecchia app (funzione non presente nella prima versione: per questo è consigliabile conservare anche il dispositivo e i dati Safari).

NOTA
I dati restano locali sul dispositivo. Il backup è manuale tramite file JSON. Le notifiche push non sono incluse: su iOS richiedono un'infrastruttura di push e autorizzazioni specifiche; non sarebbe corretto promettere notifiche affidabili offline senza un servizio aggiuntivo.
