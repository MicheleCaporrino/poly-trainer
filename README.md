# poly-trainer

Mini app per allenare i poliritmi (3:2, 4:3, 5:4, 7:4…) mentre il PC sputa fuori build e task.
Un file, zero dipendenze: Web Audio API + vanilla JS.

## Run

    python -m http.server 8080   # poi http://localhost:8080

## Controlli

| Tasto | Azione |
|---|---|
| `Space` | play / stop |
| `Ctrl`+`←`/`→` | ciclo preset poliritmi |
| `↑` / `↓` | BPM ±5 |
| `Numpad 1-7` | seleziona l'ottava del piano |
| click sui tasti | suona il piano |
| `A`…`K` | suona: bianchi `A S D F G H J`, neri `W E T Y U`, `K` = Do↑ |
| pulsante `Runaway` | demo intro: suona e evidenzia tasti e ottava |

Voci: acuto (blu) = ritmo A, grave (arancio) = ritmo B, che batte il tempo (BPM).
Il ciclo è comune: A e B completano i loro colpi nella stessa durata della barra.

## Architettura (v0.1)

- Scheduler lookahead: `setInterval` 25 ms, schedula 120 ms avanti su `AudioContext.currentTime` → timing preciso, niente drift.
- Eventi visivi accodati a schedule-time (ordinati) e consumati in rAF → dots sincronizzati con l'audio.

## Workflow dev (container Kiri, `--network host` per il bug NAT del bridge)

    # host (PowerShell)
    kiri run --rm -it --name polydev --network host python:3 bash
    # container: device flow GitHub → export TOKEN=..., poi
    cd /app
    git remote add origin https://x-access-token:$TOKEN@github.com/MicheleCaporrino/poly-trainer.git
    git add -A && git commit -m "..." && git push

Push SEMPRE prima di `exit`: il container è effimero, il token muore con lui.

## Progress

- [x] **v0.1** — motore poliritmi (10 preset), visual dots, piano numpad con ottave mobili, BPM live
- [x] **v0.1.1** — UX: etichette A/B, barra di ciclo, tastiera visiva cliccabile
- [x] **v0.1.2** — piano a ottava reale (bianchi+neri), numpad = ottava, lettere A-K
- [x] **v0.1.3** — layout definitivo (U=La#, J=Si, K=Do↑) + demo Runaway

## Roadmap

- [ ] **v0.2** — modalità tap: suona il ritmo A in tempo, misura scarto in ms e score
- [ ] **v0.3** — accent control: scegliere quale voce tiene l'accento
- [ ] **v0.4** — ear training: ascolta un poliritmo cieco e indovinalo
- [ ] **v0.5** — progressi persistenti (localStorage) + statistiche
