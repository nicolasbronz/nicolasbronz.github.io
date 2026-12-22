# Nicolas Bronzetti — portfolio

Questo repository pubblica il sito tramite GitHub Pages usando l'archivio completo del portfolio come asset di una Release. Questo conserva immagini, video e PDF senza doverli caricare uno per uno nel repository.

## Pubblicazione iniziale

1. Apri **Settings → Pages**: https://github.com/nicolasbronz/nicolasbronz.github.io/settings/pages e imposta **Build and deployment → Source** su **GitHub Actions**.
2. Vai su **Releases → Create a new release**: https://github.com/nicolasbronz/nicolasbronz.github.io/releases/new
3. Inserisci il tag `v1.0.0` e un titolo come `Portfolio v1.0.0`.
4. Trascina negli allegati il file `portfolio_nicolas_bronzetti_github_pages.zip` scaricato dalla conversazione. Non rinominarlo.
5. Premi **Publish release**. Il workflow “Publish portfolio to GitHub Pages” scaricherà lo ZIP ed effettuerà il deploy automaticamente.

Il sito sarà pubblicato su https://nicolasbronz.github.io/ quando il workflow in **Actions** risulterà completato con esito positivo. Se il workflow non parte, verifica che GitHub Actions sia abilitato nel repository.
