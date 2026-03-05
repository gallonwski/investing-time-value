Quando iniziare? Quanto costa aspettare 10 anni.
Questo progetto analizza l'impatto finanziario di posticipare l'inizio di un piano di accumulo (PAC) azionario di 10 anni. La simulazione confronta due investitori identici per versamento mensile, mercato di riferimento, reinvestimento dei dividendi e orizzonte temporale, ma con un divario di 10 anni nell'età di inizio (25 anni vs 35 anni, con uscita a 65 anni).

Obiettivo
Quantificare il costo di rimandare di 10 anni l'avvio di un piano di accumulo azionario.

Metodologia
Download e Preparazione Dati: Utilizzo dei dati storici del mercato azionario statunitense (indice S&P 500) dal 1871 a oggi, includendo prezzi, dividendi e inflazione (dal dataset Shiller). Per robustezza, viene eseguita anche una simulazione con un indice azionario globale (VT ETF) dal 2008.

Calcolo dei Rendimenti: I rendimenti mensili total return sono calcolati includendo la crescita del prezzo e il reinvestimento dei dividendi, corretti per l'inflazione se USE_REAL_RETURNS è impostato su True (come consigliato per parlare in termini di potere d'acquisto).

Parametri della Simulazione:

Versamento mensile: €300
Lump sum iniziale: €0
Gap di inizio: 10 anni
Durata investimento Investitore A: 40 anni
Durata investimento Investitore B: 30 anni
Simulazione Rolling: La simulazione viene eseguita su tutti i possibili anni di avvio disponibili nel dataset storico. Per ogni punto di partenza, vengono calcolati i capitali finali per l'Investitore A (che inizia prima) e l'Investitore B (che inizia 10 anni dopo), e viene registrato il rapporto A/B.

Analisi Statistica: Vengono calcolati i percentili (p10, p25, p50, p75, p90) del rapporto A/B per comprendere la distribuzione del vantaggio. Si calcolano anche le probabilità di superare determinate soglie di vantaggio (es. 2x, 3x).

Visualizzazione dei Risultati:

Istogramma della distribuzione del rapporto A/B con evidenza dei percentili chiave.
Grafico CDF (Cumulative Distribution Function) del rapporto A/B.
Un esempio del percorso del capitale accumulato nel caso mediano, mostrando il valore del portafoglio in euro per entrambi gli investitori.
Timeline del rapporto A/B per anno di partenza, per mostrare come il vantaggio sia variato storicamente.
Un confronto specifico tra due date di inizio realistiche (es. 2006 vs 2016) per illustrare l'effetto nel breve-medio periodo recente.
Scomposizione del capitale finale tra versamenti e rendimenti generati per evidenziare l'effetto dell'interesse composto.
Risultati Chiave
Vantaggio Mediano: Iniziare 10 anni prima produce, nella mediana storica, un capitale finale circa doppio rispetto a chi inizia dopo.
Vantaggio Superiore: Nel quartile superiore, il vantaggio spesso supera tre volte il capitale finale.
Probabilità di Vantaggio: C'è una probabilità del 100% che iniziare prima porti a un capitale finale maggiore.
Fonte del Vantaggio: L'effetto non deriva solo dai maggiori versamenti (che sono anch'essi maggiori per l'Investitore A), ma soprattutto dalla crescita composta che agisce per un periodo più lungo sul capitale accumulato nei primi anni.
Conclusioni
I risultati indicano chiaramente che, a parità di strategia, il tempo è un determinante strutturale dell'esito di lungo periodo di un investimento. Posticipare l'inizio di un piano di accumulo può comportare una perdita di ricchezza sostanziale, evidenziando l'importanza di iniziare a investire il prima possibile.


[ ]
