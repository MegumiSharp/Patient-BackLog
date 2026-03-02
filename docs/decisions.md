# Definizione del Prodotto

Benché il seguente contenuto sia ad uso personale, ho deciso di attenermi a uno standard aziendale per sviluppare questa applicazione nel modo più strutturato possibile.

**BackLog Game Manager** è una web application progettata per permettere all'utente di tenere traccia dello storico di videogiochi che sta *giocando*, che *giocherà* e che ha già *giocato*. Questo viene veicolato tramite un'interfaccia moderna e interattiva che permette di modificare in tempo reale le liste, senza soluzione di continuità. Delle statistiche che registrano il tempo giocato e la quantità di giochi in ciascuna lista sono affiancate dalla pagina **Discovery**, dove si potranno esplorare videogiochi scelti casualmente.

Una companion chiamata ***Mimi*** sarà presente all'interno dell'applicazione: fornirà dialoghi e consigli personalizzati al videogiocatore in base a ciò che sta giocando.

L'applicazione avrà un **sistema multi-utente** e una **persistenza dei dati** tramite database. Utilizzerà **IGDB** per recuperare le informazioni sui videogiochi.

### Flusso dell'Applicazione

1. All'avvio, l'applicazione richiede il login. Trattandosi di un'app personale e da NAS, un modal di login con uno sfondo a tema videogiochi è la soluzione ideale.
2. Al primo accesso, *Mimi* guida l'utente con un mini tutorial visivo (come immagine o modal) che mostra le funzionalità principali.
3. La **homepage** presenta una barra laterale sinistra con le categorie navigabili: `All`, `Playing`, `Backlog`, `Completed`, `Dropped`, `Statistics`, `Wishlist` e `Discover`.
4. Sulla destra si trova la **sezione principale**, che mostra il contenuto della categoria selezionata.
5. La sezione **All** funge da homepage aggregata: mostra statistiche, una barra di ricerca e una libreria visiva dei giochi (fusione tra la pagina statistiche e le altre sezioni).
6. Ogni gioco dispone di una **pagina dedicata** con informazioni e metadati.


### Profilo Utente

Il profilo dell'utente include:
- Foto profilo modificabile
- Username e password aggiornabili
- Impostazioni di preferenza per attivare/disattivare la companion *Mimi*
- Connessione a **Steam** per recuperare le ore di gioco dei titoli in *Playing* *(possibile espansione futura ad altri servizi)*


### Mimi — La Companion

*Mimi* è una companion in formato PNG posizionata nella barra laterale sinistra. Dispone di una dialogue box e di animazioni limitate (squish) per fornire all'utente insight e fun fact dal mondo videoludico.

- È **disattivabile** dalle impostazioni
- Di default interviene solo in risposta a interazioni dell'utente (es. cambio pagina)
- Cliccandola direttamente, fornisce consigli personalizzati al giocatore
- La sua personalità ha un tono leggermente **tsundere** 🎮

------------
# Data Modelling

Il database dell'applicazione gestisce:

- Un sistema **multi-utente**
- La **cifratura della password** degli utenti
- Le **impostazioni** di ciascun utente
- Le **liste di giochi** per categoria di ogni utente
- Gli **account esterni collegati** (es. Steam) per recuperare informazioni come il tempo di gioco
- Una **tabella di cache/debounce** per i giochi recuperati da IGDB, che consente di salvare i dati sia in forma relazionale che raw, riducendo le chiamate all'API

![database relationship](docs_resources/database_edr.svg)



## Struttura delle Tabelle

1. **`user_settings`** — Impostazioni dell'utente (es. companion Mimi attiva/disattiva); espandibile in futuro.
2. **`users`** — Dati degli utenti: username, email e password.
3. **`users_games`** — Giochi inseriti dall'utente in qualsiasi lista o aggiunti alla wishlist.
4. **`games`** — Cache dei videogiochi recuperati da IGDB. Se un gioco è già presente, si evita una nuova chiamata all'API esterna.
5. **`user_platform_accounts`** — Informazioni degli account di piattaforme esterne collegati al profilo utente.