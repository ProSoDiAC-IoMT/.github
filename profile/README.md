# Internet of Medical Things

**Laurea Magistrale in Bioingegneria (LM-21), curriculum Neurobioingegneria · Università di Messina · a.a. 2026/2027**

Questa è la pagina di riferimento del corso: qui trovi com'è organizzato, che cosa farai, come ci si prepara all'esame e dove si trova il materiale.

## Il corso in breve

| | |
|---|---|
| **Insegnamento** | Internet of Medical Things [A003269], ING-INF/05, **6 CFU** |
| **Docente** | prof. Fabio Orazio Mirto |
| **Periodo** | primo semestre, dal 14/09/2026 al 18/12/2026 |
| **Ore** | 48: **24 di lezione** + **24 di esercitazione** in laboratorio |
| **Frequenza** | non obbligatoria |
| **Lingua** | italiano (README e relazione si possono scrivere anche in inglese, senza effetto sul voto) |
| **Esame** | un **progetto** (da solo o in gruppo di 2-3) + una **discussione orale individuale** |

## Di cosa parla

Come si costruisce un sistema sanitario connesso, dal sensore al medico: dispositivi e microcontrollori, cloud e container, protocolli di comunicazione (MQTT, REST, BLE), standard dei dati clinici (HL7 FHIR), streaming e database per serie temporali, machine learning su dati clinici, e poi sicurezza, privacy e inquadramento regolatorio.

Non serve essere programmatori esperti: serve soprattutto saper **spiegare che cosa hai fatto e perché**.

## Come funziona: lezioni, laboratorio, progetto

```
 Lezioni (12 × 2 h)         Esercitazioni (12 × 2 h)          Esame
 teoria, casi, discussione  →  costruisci il progetto, passo   →  progetto + orale
                               dopo passo
```

- **Lezioni**: slide interattive, con schemi, casi studio e fonti citate.
- **Esercitazioni**: 12 moduli pratici. **Non sono valutati**: servono a costruire, un pezzo alla volta, il tuo progetto.
- **Milestone** durante il corso: ricevi feedback, **senza voto**.
- Puoi **lavorare da solo o in gruppo da 2-3 persone**, scegli tu con chi.

### Il progetto fil rouge

Una pipeline di monitoraggio remoto simulata, uguale per tutti nel suo nucleo:

```
 Sensore / ESP32  →  Gateway  →  Broker MQTT + servizio di ingestion  →  Database + dashboard
                                         │
                      FHIR · pseudonimizzazione · anomaly detection
```

Tutti sviluppano lo stesso **nucleo comune**, partendo da un codice di partenza già pronto. Poi ogni persona sceglie un **modulo di approfondimento** (un gruppo di tre ne fa tre). Se hai un'idea tua, puoi proporre uno scenario o un modulo con una scheda di una pagina, da concordare con il docente entro la settimana 3.

## Programma

| Lezione | Argomento | Esercitazione abbinata |
|---|---|---|
| 1 | Introduzione all'IoMT e architettura | Modulo 1: sensoristica, ADC e deep sleep su ESP32 |
| 2 | Microcontrollori, microprocessori ed edge | Modulo 1 |
| 3 | Cloud computing, astrazione e virtualizzazione | Modulo 2: Docker e ambiente cloud locale |
| 4 | Cloud: servizi, applicazioni e rischi | Modulo 3: servizio di ingestion e API REST |
| 5 | Paradigmi di comunicazione | Modulo 4: MQTT e Mosquitto |
| 6 | Protocolli IoT | Modulo 5: prestazioni REST e MQTT, profili BLE GATT |
| 7 | Dati biomedici e standard | Modulo 6: HL7 FHIR, LOINC e UCUM · Modulo 7: privacy by design e pseudonimizzazione |
| 8 | Streaming e database NoSQL | Modulo 8: stream processing · Modulo 9: database di serie temporali e dashboard |
| 9 | Machine learning su dati clinici | Modulo 10: ML clinico e validazione per soggetto |
| 10 | Soluzioni intelligenti per IoMT | Modulo 11: anomaly detection, IDS e spiegabilità |
| 11 | Sicurezza IoMT: minacce e soluzioni | Modulo 12: TLS, ACL, STRIDE e qualificazione regolatoria |
| 12 | Machine learning per la sicurezza e chiusura | Modulo 11 |

## Come si viene valutati

- L'esame è il **progetto** più una **discussione orale individuale** sul progetto.
- Si valutano la pipeline di base, il modulo di approfondimento, la qualità dei dati e la validazione, sicurezza e privacy, la documentazione e la discussione orale.
- Sono individuali il modulo di approfondimento e l'orale; il resto è di gruppo.
- Se alla discussione emerge che non conosci parti importanti del progetto, i punti di gruppo possono essere ridotti per te.
- Se non sei soddisfatto, puoi migliorare il progetto e ripresentarlo in un appello successivo.
- Il voto è in trentesimi, con eventuale lode.

I criteri completi e la griglia dei punteggi sono in un documento separato, pubblicato dal primo giorno.

## Per cominciare

1. **Accedi al portale del corso** con matricola e password: lì trovi le slide delle lezioni e le guide delle esercitazioni. *[indirizzo del portale: da inserire]*
2. **Prepara il laboratorio**: dal repository [`iomt-lab`](https://github.com/ProSoDiAC-IoMT/iomt-lab) usa **Use this template** per copiarlo nel tuo account. È la base su cui costruirai il progetto.
3. **Installa gli strumenti**: Git, Python 3.12, Docker (con Docker Compose) e un editor di codice. Per il modulo 1 basta il simulatore online Wokwi, non serve hardware.
4. **Scegli come lavorare**: da solo o in gruppo. Un form di preferenze (livello di partenza e moduli che ti interessano) ti verrà comunicato a lezione; confermi la tua scelta entro la **settimana 3**.

### Regole del repository di laboratorio

- Mai nel repository: file `.env`, chiavi private, password, token.
- Mai dati reali di pazienti: solo dati simulati o dataset pubblici, nel rispetto della loro licenza.
- Se un modulo non è andato a buon fine, chiedi al docente il punto di ripartenza di quel modulo.

## Dopo il corso

Un buon progetto può diventare il punto di partenza per una **tesi** o un **tirocinio**. Se ti interessa, indicalo nel form: ne parliamo a fine corso. I posti per tesi sono limitati e non c'è un accesso automatico.

## Repository dell'organizzazione

| Repository | A cosa serve |
|---|---|
| [`iomt-lab`](https://github.com/ProSoDiAC-IoMT/iomt-lab) | codice di partenza e test per le 12 esercitazioni |
