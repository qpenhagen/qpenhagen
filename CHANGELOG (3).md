# Changelog

What we build, day by day. Newest first.

## 2027-01-01
- **AQT IBEX-Q1 (trapped ion) first paid run sent.** Bell pair, 10 shots, 0.5885 USDG. It is in the machine's queue; the receipt fills in by itself when the result comes back.
- Wallet button no longer blinks to *Connect wallet* while a run is in progress.

## 2026-12-31
- **Four real quantum computers open.** IQM Garnet (20 qubits), IQM Emerald (54 qubits) and AQT IBEX-Q1 joined Rigetti Cepheus-1. IonQ Forte-1 still shows *Opening soon*.
- **Real-hardware runs through the site, paid in USDG on Robinhood Chain (plus one free first run):**
  - Rigetti Cepheus-1, Bell pair, 100 shots: 95 of 100 landed on |00⟩ or |11⟩ (54 and 41), 5 were hardware noise. Receipt #A34FB0EA.
  - IQM Garnet, Bell pair, 10 shots (free first run): a 6 / 4 split between |00⟩ and |11⟩. Receipt #A109D462.
  - IQM Emerald, Bell pair, 10 shots: 7 × |11⟩, 3 × |00⟩. Receipt #09D44E8C.
- **Quantum Agent is live.** Ask in plain words ("flip a quantum coin"). The agent picks a machine, shows the price, and explains the result. You approve and pay for every run yourself. First agent run: Rigetti, Bell pair, 7 × |00⟩, 3 × |11⟩. Receipt #26C4EE55.
- **Safer payments.**
  - Busy blockchain connections are retried automatically.
  - A payment is never used twice.
  - If the page loses the answer after you pay, the same payment picks the run back up.
  - A paid run that fails on the machine is recorded for refund. A failed free run gives your free try back.
- **Hardware runs never show made-up results.** If a real run fails, you see a clear message, not a demo number.
- **Account page:** your wallet is your account. Overview shows runs, machines used and USDG spent. Payments lists every payment with a link to Robinhood Chain.
- **Wallet menu:** copy address, view on chain, disconnect.
- Homepage shows the **last real run** from the receipts, instead of a demo number.
- Circuit Library: Coin, Bell pair and GHZ open straight on real hardware in the Playground.
- Cleaner pages: centered titles, a Home button on every page, and *Coming soon* items grouped at the bottom of each menu.

## 2026-12-29
- **First run on real quantum hardware.** Amazon opened Rigetti Cepheus-1 (108 qubits) for our account, and the site switched it on by itself.
- Task #025c1287: one qubit in superposition, 10 shots, measured on the real chip. Result: 4 × |0⟩, 6 × |1⟩, true quantum randomness.
- The full path works end to end: website → Amazon Braket → real quantum chip → result → receipt.
- Other machines still show *Opening soon* until Amazon opens them.

## 2026-12-27
- **Public roadmap.** What is live today, what opens next, and what comes later, in one page.

## 2026-12-26
- **Honest visitor stats on the public page.** Bots and crawlers are now filtered out, so we only count real people.
- Privacy first: no cookies and no personal data collected.

## 2026-12-23
- Public page now says where we launch: **Coming soon on Robinhood Chain**.
- Link previews (X, messages) carry the same line.

## 2026-12-22
- **New entanglement core on the homepage:** a dilution refrigerator, the machine that keeps real qubits near absolute zero. Live light runs down the wiring to the processor; every simulated Bell-pair shot makes the chip answer.
- Live data panel beside it: the Bell circuit (H + CNOT), signal trace, and |00⟩ / |11⟩ results updating in real time. Clearly labeled *simulated* until hardware opens.
- Mobile: the machine sits between live data cards (shots, match, coherence, results), with the full panel below.
- Top menu now stays solid while scrolling.
- **Payments live on the backend.** Receipts, free runs and payment records now have their storage.
- **Opening soon mode.** The site asks AWS every hour whether each machine is open to us, with a check that creates no task and costs nothing. Closed machines show *Opening soon*, the payment screen never opens for them, and they switch on by themselves the moment AWS opens them.
- Free runs are protected: a run on a closed machine never uses up your free try.
- GitHub home for the project.

## 2026-12-21
- IonQ Forte-1 runs at 100 shots minimum (AWS rule), shown clearly in the playground.
- Homepage dial and machine tabs keep their state after a run.
- Rigetti Ankaa-3 was retired by AWS; Rigetti runs now go to Cepheus-1 (108 qubits).

## 2026-12-20
- **Live machine status** from Amazon Braket: online, next opening window in UTC, queue size.
- **Wallet + USDG checkout** on Robinhood Chain: connect, switch network, pay, run.
- **Receipts page** with all runs and *my runs*, each linked to its payment on the explorer.
- Playground: price shown live per machine and shot count.
- A failed paid run is recorded for refund automatically.

## 2026-12-17
- Real hardware wiring: IonQ, IQM Garnet and Emerald, Rigetti, AQT through one AWS account.
- Hardware runs are off by default and capped in shots, so nothing can run by accident.
- Queued tasks keep being tracked until the machine returns a result.

## 2026-12-15
- First version of the site: homepage, machines catalog, playground, learn pages (Bloch sphere, circuits, randomness, birth of quantum computing).
- Simulator runs live on Amazon Braket SV1.
- Pricing model fixed: Amazon Braket cost + 10%, first small run free.
