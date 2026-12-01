<div align="center">

# Binderly

**Il tuo catalogo di carte, in ordine e curato.**

Un'app gratuita per computer per catalogare, organizzare e valutare le tue carte di **Magic: The Gathering**, **Pokémon**, **Yu-Gi-Oh!** e **Disney Lorcana**.

[**Scaricala dal Microsoft Store**](https://apps.microsoft.com/detail/9P7PPFDJPF7T) ·
[**Scarica gli installatori**](../../releases/latest) ·
[Sito](https://binderlyapp.com) ·
[Informativa sulla privacy](privacy.md)

[English](README.md) · **Italiano**

</div>

---

> **Questo repository è il punto di download.** Contiene gli installatori ufficiali di Binderly e i file che l'app usa per aggiornarsi. Il codice sorgente è proprietario e non è pubblico.

## Download

| Sistema | Come scaricarlo |
| --- | --- |
| **Windows** | [Microsoft Store](https://apps.microsoft.com/detail/9P7PPFDJPF7T) (gli aggiornamenti li porta lo Store), oppure l'installatore dalla pagina [Releases](../../releases/latest) |
| **macOS** | File `.dmg` da [Releases](../../releases/latest), per Apple Silicon e per Intel |
| **Linux** | File `.AppImage` o `.deb` da [Releases](../../releases/latest) |

Ogni versione ha gli installatori per tutti i sistemi: scegli il file adatto al tuo e avvialo.

## Aggiornamenti

- **Versione del Microsoft Store:** ci pensa lo Store.
- **Versione scaricata da qui:** l'app controlla da sola se ci sono nuove versioni (al massimo una volta al giorno) e ti propone l'aggiornamento. Nessun servizio in background, nessuna telemetria.

## Verifica il file scaricato

Ogni installatore è costruito dal workflow pubblico [`build.yml`](.github/workflows/build.yml) di questo repository e ha un'attestazione di provenienza firmata. Con la [GitHub CLI](https://cli.github.com/) puoi controllare che un file venga davvero da quel workflow:

```bash
gh attestation verify <file-scaricato> --repo Binderly/binderly-releases
```

## Privacy

Senza account Binderly non raccoglie dati personali: la collezione resta sul tuo computer. Leggi l'[informativa completa](privacy.md) (anche su [binderlyapp.com/privacy](https://binderlyapp.com/privacy)).

## Per chi gestisce il repository

`.github/workflows/build.yml` è una copia di `ci/public-build.yml` del repository privato del codice. **Non modificarlo qui**: il rilascio si ferma se le due copie differiscono.

## Licenza e avvertenze

Il codice sorgente è proprietario. Tutti i diritti riservati.

Binderly è un progetto non ufficiale, creato da un appassionato. Non è affiliato, approvato né sponsorizzato da alcun editore di giochi di carte, tra cui Wizards of the Coast, Konami, The Pokémon Company e Ravensburger. Nomi, immagini e simboli delle carte appartengono ai rispettivi proprietari.
