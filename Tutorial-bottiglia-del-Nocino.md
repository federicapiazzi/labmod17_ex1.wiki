
# Tutorial per modellare una bottiglia del Nocino.

## Hot keys e comandi principali utilizzati.

* **T**: vista top
* **F**: vista front
* **L**: vista left
* **W**: move
* **R**: scale
* _swift loop_ a cui ho assegnato la mia hot key **Shift+S**
* _edit poly_ modifier
* _turbosmooth_ modifier
* _extrude_

## 1. Preparazione dell'area di lavoro.

Inseriamo le 3 immagini di riferimento all'interno dello spazio di lavoro, posizionandole come mostrato nell'immagine.

Assicuriamoci di averle disposte in modo da poter avere il solido centrato all'origine.

## 2. Creazione del solido di partenza.

Inseriamo un cilindro assicurandoci che i suoi _height segments_ siano pari a 1 e i suoi lati, o _sides_, siano pari a 16. In questo momento la sua altezza e il suo raggio non importanti, perché li andremo a modificare in seguito.

Posizioniamolo all'origine assicurandoci che le sue coordinate siano uguali a (0;0;0) nella barra in basso a destra del nostro spazio di lavoro.

## 3. Modifica del solido di partenza.

Per facilitare la modellazione, procediamo a rendere il nostro solido trasparente premendo **Alt+X**. 
> Se l'operazione non va a buon fine, cliccare sull'oggetto con il tasto destro, selezionare _object properties_ e assicurarsi che le nell'area _display properties_ sia selezionato _by object_ e non _by layer_, e che _see-through_ sia spuntato.

Procediamo dunque alla modifica del solido: clicchiamo con tasto destro sull'oggetto e selezioniamo _convert to:_ e poi _convert to editable poly_. 
Nell'area di modifica del solido, selezioniamo il modifier _edit poly_. 
> Questa operazione non è strettamente necessaria perché _edit poly_ ha le stesse funzioni di _editable poly_, ma è consigliata in quanto ci permette di tornare al nostro solido iniziale in caso di errori, poiché basta eliminare il modifier per eliminare tutte le azioni compiute al suo interno e tornare allo stato di modellazione precedente.

Procediamo dunque a scalare il nostro cilindro in modo da avere una corrispondenza tra la larghezza del solido e quella della bottiglia visibile nell'immagine. 

Premere **R** che attiverà la funzione _scale_, e scalare uniformemente il solido mantenendo le sue proporzioni. Si consiglia di effettuare l'operazione con vista dall'alto premendo **T**, che attiva la vista _top_.

Sistemiamo l'altezza del cilindro facendo in modo che corrisponda all'inizio del collo nell'immagine frontale dalla visualizzazione _front_, comando **F**.
Selezioniamo la funzione _polygon_ del nostro modifier premendo **4**, selezioniamo la faccia superiore del nostro solido, premiamo **W** per attivare la modalità _move_ ed estrudiamo la faccia lungo l'asse z trascinando con il mouse lungo la freccia blu del pivot fino a raggiungere l'altezza desiderata.

## 4. Separo la parte del collo da quella del corpo.

Dato che il collo della bottiglia ha una forma circolare e il corpo no, devo separare le due parti per modificare la forma del corpo liberamente senza compromettere la forma regolare che mi servirà per modellare il collo.

Aggiungo un nuovo loop con la funzione _swift loop_ per cui io ho impostato una hot key, **Shift+S**, e lo posiziono come mostrato nella figura, nella parte alta del cilindro.

Infine uso nuovamente il comando scala (**R**) per restringere uniformemente il collo della bottiglia dopo aver selezionato la faccia superiore del cilindro (nella modalità _polygon_ selezionabile con **4**), assicurandomi di rispettare le dimensioni del collo visualizzando il modello dall'alto con **T**.

## 5. Modifico la parte inferiore del solido per creare il corpo.



