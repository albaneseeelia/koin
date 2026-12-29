# koin

Web app per dividere le spese di un evento tra amici: chi ha pagato, per chi, e chi deve quanto a chi.

- `index.html`: tutta l'app, senza passaggi di compilazione.
- `regole-database.json`: regole da pubblicare in Firebase Realtime Database (scheda Rules).

Ogni evento ha un link proprio. Chi ha il link può vedere e modificare le spese di quell'evento; l'elenco degli eventi non è leggibile da nessuno.

Lo Storico registra ogni aggiunta, modifica ed eliminazione con il nome scelto su quel telefono. `lib/` e `fonts/` servono solo a creare il PDF.
