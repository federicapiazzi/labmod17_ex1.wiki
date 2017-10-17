## Hot keys e comandi principali utilizzati.

* **T**: vista top
* **F**: vista front
* **L**: vista left
* **W**: move
* **R**: scale
* **X**: cerca comando
* _swift loop_ a cui ho assegnato la mia hot key **Shift+S**
* _edit poly_ modifier
* _turbosmooth_ modifier
* _extrude_

## 1. Preparazione dell'area di lavoro.

Inseriamo le 3 immagini di riferimento all'interno dello spazio di lavoro, posizionandole come mostrato nell'immagine.

Assicuriamoci di averle disposte in modo da poter avere il solido centrato all'origine.

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/1%20m.png?raw=true)

## 2. Creazione del solido di partenza.

Inseriamo un cilindro assicurandoci che i suoi _height segments_ siano pari a 1 e i suoi lati, o _sides_, siano pari a 16. In questo momento la sua altezza e il suo raggio non importanti, perché li andremo a modificare in seguito.

Posizioniamolo all'origine assicurandoci che le sue coordinate siano uguali a (0;0;0) nella barra in basso a destra del nostro spazio di lavoro.

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/2%20m.png?raw=true)

## 3. Modifica del solido di partenza.

Per facilitare la modellazione, procediamo a rendere il nostro solido trasparente premendo **Alt+X**. 
> Se l'operazione non va a buon fine, cliccare sull'oggetto con il tasto destro, selezionare _object properties_ e assicurarsi che le nell'area _display properties_ sia selezionato _by object_ e non _by layer_, e che _see-through_ sia spuntato.

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/3_object%20prop.PNG?raw=true)

Procediamo dunque alla modifica del solido.
Dopo aver selezionato il solido, premiamo **X** e digitiamo all'interno della casella che compare _convert to editable poly_ e lo andiamo a cliccare, quindi premiamo nuovamente **X** e digitiamo _edit poly_.
> Questa operazione non è strettamente necessaria perché _edit poly_ ha le stesse funzioni di _editable poly_, ma è consigliata in quanto ci permette di tornare al nostro solido iniziale in caso di errori, poiché basta eliminare il modifier per eliminare tutte le azioni compiute al suo interno e tornare allo stato di modellazione precedente. Consiglio di agiungere un _edit poly_ modifier all'inizio di ogni passaggio del tutorial.

Ora andiamo a scalare il nostro cilindro in modo da avere una corrispondenza tra la larghezza del solido e quella della bottiglia visibile nell'immagine. 

Premere **R** che attiverà la funzione _scale_, e scalare uniformemente il solido mantenendo le sue proporzioni. Si consiglia di effettuare l'operazione con vista dall'alto premendo **T**, che attiva la vista _top_.

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/3_%20scalo%20solido.PNG?raw=true)

Sistemiamo l'altezza del cilindro facendo in modo che corrisponda all'inizio del collo nell'immagine frontale dalla visualizzazione _front_, comando **F**.
Selezioniamo la funzione _polygon_ del nostro modifier premendo **4**, selezioniamo la faccia superiore del nostro solido, premiamo **W** per attivare la modalità _move_ ed estrudiamo la faccia lungo l'asse z trascinando con il mouse lungo la freccia blu del pivot fino a raggiungere l'altezza desiderata.

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/3altezza%20giusta%20trasparente.PNG?raw=true)

## 4. Separo la parte del collo da quella del corpo.

Dato che il collo della bottiglia ha una forma circolare e il corpo no, devo separare le due parti per modificare la forma del corpo liberamente senza compromettere la forma regolare che mi servirà per modellare il collo.

Aggiungo un nuovo loop con la funzione _swift loop_ per cui io ho impostato una hot key, **Shift+S**, e lo posiziono come mostrato nella figura, nella parte alta del cilindro.

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/4_nuovo%20loop.PNG?raw=true)

Infine uso nuovamente il comando scala (**R**) per restringere uniformemente il collo della bottiglia dopo aver selezionato la faccia superiore del cilindro (nella modalità _polygon_ selezionabile con **4**), assicurandomi di rispettare le dimensioni del collo visualizzando il modello dall'alto con **T**.

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/4_restringo%20collo.PNG?raw=true) ![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/4_restringo%20collo%20prospettiva.PNG?raw=true)

## 5. Modifico la parte inferiore del solido per creare il corpo.

In questo passaggio andremo a modificare la forma del solido in modo che i suoi lati seguano il contorno della figura della bottiglia vista dall'alto. 

Per prima cosa premiamo **T** per poter lavorare dall'alto. Premiamo dunque **1** per visualizzare i vertici della figura, e andiamo a selezionare 4 vertici del solido speculari rispetto alla metà della bottiglia, come mostrato nella figura qui sotto a sinistra.

E' molto importante che si lavori selezionando sempre 4 vertici in questo modo per preservare la simmetria della bottiglia.

Procediamo dunque scalando i vertici, questa volta in modo non uniforme, per seguire la forma della bottiglia. Premiamo **R** e procediamo a deformare il cilindro premendo sugli assi X e Y del gizmo e trascinando il mouse fino ad ottenere un risultato simile a quello mostrato nell'immagine sotto a destra.

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/5_selezione%20vertici.PNG?raw=true) ![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/5_scalo%20vertici.PNG?raw=true)

Procedo in questo modo per tutti i vertici, selezionandone sempre 4 alla volta, fino ad ottenere un risultato come quello mostrato nell'immagine qui sotto.

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/5_risultato.PNG?raw=true)

## 6. Definizione della forma del corpo.

In questo passaggio andremo a definire la forma del corpo della bottiglia ulteriormente, aggiungendo nuovi loops con il comando _swift loop_ a cui ho impostato hot key **Shift+S** e scalandoli per raggiungere la forma desiderata.

Sarà necessario alternare la vista frontale **F** e quella laterale sinistra **L**.

Aggiungiamo alcuni loop con _swift loop_, ed iniziamo a procedere come mostrato nelle immagini qui sotto: dopo aver messo la vista frontale con **F**, selezionando i vertici che giacciono su di un piano orizzontale, li scaliamo lungo l'asse x con *R*, mettiamo la vista laterale con **L**, ripetiamo l'operazione scalando lungo l'asse x.

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/6_a%20mod%20vertex%20scalo%20da%20f%20lungo%20x.PNG?raw=true) ![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/6_a%20scalo%20da%20l%20lungo%20x.PNG?raw=true) 

Passiamo dunque ad un'altra serie di vertici complanari proseguendo nello stesso modo. E' possibile usare il comando _move_ *W* per spostare lungo l'asse z i vertici (tutti insieme) per raggiungere la posizione desiderata, come mostrato.

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/6_b%20move.PNG) ![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/6_b%20scalo.PNG) ![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/6_b%20scalo%20f.PNG)

Il risultato finale dovrebbe essere simile a questo:

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/6_risultato%20fronte.PNG) ![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/6_risultato%20lato.PNG) ![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/6_risultato%20prosp.PNG)

## 7. Modellazione del collo.

A questo punto procediamo nella modellazione del collo come fatto per il corpo della bottiglia. 

Dato che non abbiamo ancora il solido su cui lavorare, procediamo selezionando la faccia in corrispondenza dell'inizio del collo e la estrudiamo (**X** e poi digitare _extrude_), dopodiché aggiungiamo loops, li scaliamo e li muoviamo fino ad ottenere un risultato soddisfacente.

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/7_%20estrudo%20collo.PNG) ![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/7_collo%20e%20tappo.PNG)

La bottiglia modellata finora si presenta in questo modo dopo aver applicato il _turbosmooth_:

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/8_risultato%20semplice.PNG)

## 8. Tappo.

Il risultato ottenuto finora è già una rappresentazione abbastanza accurata e fedele della bottiglia del Nocino, come si può vedere nell'immagine a sinistra. Dalle foto non è ben evidente, ma nella realtà si può osservare che il tappo ha delle piccole sporgenze che ho deciso di provare a realizzare. Ho quindi modellato a parte il nuovo tappo più dettagliato e lo ho poi scalato e posizionato al suo posto, eliminando il vecchio tappo (foto a destra).

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/8_collo%20semplice.PNG) ![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/8_tappo%20complesso.PNG)