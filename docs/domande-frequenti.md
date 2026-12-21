---
title: Domande frequenti
slug: domande-frequenti
description: Risposte alle domande più comuni su DataCivicLab.
---

# Domande frequenti

## Devo saper programmare per contribuire?

No. Il punto di ingresso principale sono le Discussion — basta una domanda
chiara su dati pubblici. Se vuoi contribuire con codice, ci sono `good first issue`
in vari repo, ma non è l'unico modo.

Vedi [come-contribuire](/docs/come-contribuire/).

## Posso usare gli agenti AI per contribuire?

Sì. Il Lab espone un server MCP (`dataciviclab`) che dà agli agenti la
stessa bussola che usiamo noi: trovare i dataset, verificarli con SQL sui
dati pubblicati e partecipare alle Discussion. Gli agenti operano con le
stesse regole delle persone — i numeri si verificano con una query, le PR
passano da review umana.

Vedi [Agenti AI nel Lab](/docs/agenti-ai/).

## Come faccio a proporre un nuovo dataset?

Apri una [Discussion](https://github.com/orgs/dataciviclab/discussions/new?category=Domanda)
nella categoria **Domanda**. Spiega cosa vuoi capire e, se la conosci, indica la
fonte pubblica che potrebbe servire. Il team la prende in carico.

## Che differenza c'è tra Discussion e Issue?

- **Discussion** — spazio per formulare domande, esplorare idee, chiarire prima di
  decidere. Non richiede un'azione immediata.
- **Issue** — task concreto e assegnabile. Si apre quando una discussione è matura
  e serve un'azione specifica (aprire un intake, lavorare su un progetto, fixare un bug).

## Come decidiamo cosa fare?

Le priorità le tiene il maintainer, ma le idee nascono in pubblico (Discussion).
La regola è: trasparenza e traccia su GitHub. Nessuna decisione importante si
prende in privato.

## Posso usare i dataset del Lab per un mio progetto?

Sì, nei limiti della licenza di ogni fonte. Ogni dataset deriva da una fonte
pubblica con la propria licenza, che può essere in uno di tre stati:

- **verificata** dal Lab;
- **dichiarata ma non verificata**: indicata nei metadati della fonte, ma non
  ancora controllata dal Lab;
- **non dichiarata**: nessuna licenza registrata.

Oggi le schede dei dataset riportano la licenza come «dichiarata, non
verificata» quando è presente nei metadati e come «non dichiarata» quando
manca. Finché la licenza non è verificata, prima di riusare o ridistribuire i
dati controllala direttamente sulla fonte originale. In ogni caso cita la fonte
quando la licenza lo richiede.

Il codice e la documentazione di ogni repository del Lab seguono la licenza
indicata nel suo file `LICENSE`, che non copre i dati delle fonti. Citare anche
il Lab è apprezzato.

## I dati sono aggiornati?

Dipende dalla fonte. I dataset periodici vengono ri-eseguiti alla cadenza della
fonte (annuale, mensile, ecc.). Lo stato di aggiornamento è visibile nel catalogo
[data-explorer](https://dataciviclab.github.io/data-explorer/).

## Perché alcuni dataset hanno anni che sembrano vecchi?

Perché la fonte pubblica non ha ancora rilasciato dati più recenti.
Non inventiamo dati. Se una fonte è ferma al 2023, il dataset è fermo al 2023.
Il source-observatory monitora attivamente gli aggiornamenti.

## Come faccio a segnalare un errore in un dataset?

Apri una issue nella repo del progetto con link al dataset e descrizione
dell'errore. Se hai dubbi, apri prima una Discussion. Ogni errore confermato
viene corretto e tracciato.

## Cos'è un "finding"?

Un'affermazione verificabile supportata dai dati. Esempio: "Nel 2023 le
rinnovabili hanno coperto il 38% del fabbisogno elettrico italiano".
I finding sono l'unità di output pubblico del Lab. Ogni progetto ne produce
3-5, con evidenza e limiti esplicitati.

## Posso fare una domanda sul territorio (comune, regione, provincia)?

Sì, purché la risposta richieda dati pubblici e non opinioni. Il Lab lavora
su fenomeni misurabili, non su casi singoli non verificabili. Se la domanda
è "Quanto ha speso il mio comune in X?", servono dati pubblici che coprano
tutti i comuni — non possiamo fare richieste FOIA o ricerche ad hoc.

## Come si sostiene il Lab?

DataCivicLab è un progetto volontario, senza finanziamenti. Il tempo è quello
che i contributori riescono a dedicare. Per questo lavoriamo a rilascio
continuo e priorizziamo output verificabili.
