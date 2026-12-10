**Blocco A — Fondamenta PINN (3-4 settimane).** Libro cardine: **"Physics-Based Deep Learning"** di Thuerey et al. — gratuito, con notebook eseguibili, esattamente il tuo stile (physicsbaseddeeplearning.org). Affiancalo ai due paper fondativi di Raissi et al. (arXiv:1711.10561/10566) e alla review arXiv:2201.05624 che hai già in `references/PINN.md`. Esercizi: oscillatore armonico smorzato → equazione del calore 1D/2D → Burgers → problema _inverso_ (stimare la diffusività da dati sparsi e rumorosi). Sempre contro la soluzione analitica, come vuoi tu. Strumenti: PyTorch puro prima, poi **DeepXDE** per capire cosa astrarre nella tua libreria.

**Blocco B — Neural operators e surrogati (3-4 settimane).** I PINN vanilla risolvono _una_ istanza; per il controllo real-time serve una famiglia di soluzioni → **Fourier Neural Operators** (Li et al., arXiv:2010.08895) e DeepONet (arXiv:1910.03193). Questo è ciò che dà il 10³-10⁵x citato nel tuo documento. Guarda anche NVIDIA PhysicsNeMo (ex Modulus): open source, gira sui tuoi Jetson, e conoscere lo stack NVIDIA è un segnale forte per un eventuale acquirente.

**Blocco C — Stima di stato e problemi inversi (2-3 settimane).** Kalman/EKF/UKF + calibrazione bayesiana, che leghi ai PINN per il "delta fisico vs osservato" già descritto nella tua idea PdM. Riferimento hands-on: **Brunton & Kutz, "Data-Driven Science and Engineering"** (2ª ed., video lezioni gratuite di Brunton su YouTube — anche SINDy, che per te è oro: scoperta di equazioni da dati).

**Blocco D — Applicazione beachhead (4-6 settimane).** Un problema vero del verticale scelto con dati sintetici + fisica nota: melt pool 2D per LPBF, o modello termico-elettrochimico single-particle per batterie. Questo è il Gate 1 desk-research del candidato, fatto in codice.

Es. su blocco D - melt pool 2D per LPBF

1. Il Contesto Tecnologico (Cos'è il Melt Pool in LPBF?)

Nella tecnologia LPBF, un raggio laser ad altissima potenza scansiona uno strato microscopico di polvere metallica seguendo il disegno del pezzo da produrre. Nel punto esatto in cui il laser colpisce la polvere, il metallo si fonde istantaneamente creando una micro-pozza liquida: il **melt pool**.

- Il laser si muove a velocità elevatissime (spesso superiori a 1 m/s).
- La pozza si solidifica quasi immediatamente dietro al passaggio del laser.
- **Perché "2D"?** Una simulazione 3D completa richiede una potenza di calcolo enorme e tempi lunghi. Un modello **2D** (una sezione longitudinale o trasversuale della pozza) è il perfetto "beachhead": è matematicamente gestibile in 4-6 settimane, ma contiene già tutta la fisica fondamentale per capire il comportamento del processo.

---

2. Il Problema da Risolvere (La Sfida)

Il processo LPBF è estremamente instabile. Se il melt pool non è perfettamente controllato, si generano difetti strutturali invisibili a occhio nudo che possono far fallire il pezzo meccanico sotto sforzo. Le sfide fisiche principali includono:

- **Porosità e difetti:** Se il laser è troppo potente, il metallo evapora creando bolle di gas (_keyhole porosity_). Se è troppo debole, la polvere non si fonde completamente (_lack of fusion_).
- **Tensioni residue:** Gli sbalzi termici violentissimi (da oltre 1500°C a temperatura ambiente in frazioni di secondo) creano stress interni che possono deformare o spaccare il pezzo durante la stampa.
- **Dati sintetici + fisica nota:** Al candidato viene chiesto di mappare questa dinamica usando le leggi della fisica (conduzione termica, transizione di fase solido-liquido) combinate con dati generati al computer (sintetici) per prevedere la forma e la temperatura della pozza.

---

3. L'Opportunità da Cogliere (Il Valore di Business e Tech)

Risolvere questo problema tramite il codice (software) sblocca opportunità industriali enormi:

- **Controllo in tempo reale (Real-time monitoring):** Se il software del candidato riesce a simulare o prevedere la forma del melt pool in modo ultra-veloce, l'algoritmo può essere integrato nelle stampanti 3D per regolare la potenza del laser _mentre la macchina stampa_, correggendo i difetti prima che si verifichino.
- **Riduzione dei costi di R&D:** Oggi, per trovare i parametri di stampa corretti di un nuovo metallo (es. una nuova lega di titanio per l'aerospazio), le aziende procedono per tentativi ed errori, buttando via quintali di polvere costosa. Un modello predittivo accurato permette di fare i test al computer, risparmiando mesi di lavoro e decine di migliaia di euro.
- **Qualificazione del pezzo (Certificazione):** Settori come l'aerospaziale o il biomedicale richiedono certificazioni severissime. Dimostrare scientificamente attraverso i dati che il melt pool è rimasto stabile durante tutte le ore di stampa permette di certificare la qualità del componente senza doverlo distruggere per testarlo.

Riassunto per il Candidato

In questa prova di _desk-research_, l'azienda vuole vedere se sai tradurre in codice (es. Python, C++, MATLAB) le **equazioni termiche e dei fluidi** che governano questa micro-pozza di metallo fuso. Se il tuo modello 2D funziona bene, dimostri di avere le competenze per sviluppare la piattaforma software che guiderà le stampanti 3D industriali del futuro.