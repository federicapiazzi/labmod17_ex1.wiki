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

La bottiglia modellata finora si presenta in questo modo dopo aver applicato il _turbosmooth_ dandogli due iterazioni:

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/8_risultato%20semplice.PNG)

## 8. Modifica della base.

Come possiamo notare dall'immagine sottostante, la base ha un problema: c'è un ngon centrale e non ci sono abbastanza loop di supporto, quindi si crea una deformazione.

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/improvements/1_modello%20deformato.PNG?raw=true)

Procediamo dunque a visualizzare la bottiglia da sotto con *B* dopo aver eliminato il _turbosmooth_ ed aver inserito un nuovo _edit poly_. Ci si presenta una situazione di questo tipo. 

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/improvements/2_ngon.PNG?raw=true) 

Procediamo dunque aggiungendo con _swift loop_ dei loops di supporto nella parte del corpo, e con il comando _inset_ andiamo a creare dei quads alla base.

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/improvements/3_step%201.PNG?raw=true)

Ora andiamo a selezionare a due a due tutti i vertici del poligono centrale e li uniamo con _connect_. Per finire colleghiamo i due vertici alle estremità di destra e sinistra con _cut_.

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/improvements/4_risultato.PNG?raw=true)

Applicando il _turbosmooth_ nuovamente possiamo vedere che la forma è ora molto migliorata. 

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/improvements/5_risultato%20turbosmooth.PNG?raw=true)

Se ti interessa provare un'altra soluzione per eliminare l'ngon trasformandolo in quads puoi andare a vedere [in questa cartella](https://github.com/federicapiazzi/labmod17_ex1/tree/master/various) dove ho postato degli screenshots delle due soluzioni che ho provato.


## 9. Tappo.

Il risultato ottenuto finora è già una rappresentazione abbastanza accurata e fedele della bottiglia del Nocino, come si può vedere nella prima immagine qui sotto. Dalle foto di riferimento usate per modellare non è ben evidente, ma nella realtà si può osservare che il tappo ha delle piccole sporgenze che ho deciso di provare a realizzare. Ho quindi modellato a parte il nuovo tappo più dettagliato e lo ho poi scalato e posizionato al suo posto, eliminando il vecchio tappo.

![Tappo vecchio](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/8_collo%20semplice.PNG) ![Tappo nuovo](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/8_tappo%20complesso.PNG)

Iniziamo inserendo in un punto a caso (in modo che non si sovrapponga alla bottiglia) un cilindro di dimensioni a piacere con 48 lati. 

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/11_cilindro%2048%20lati.PNG)

Lo trasformiamo in una _editable poly_, procediamo eliminando tutte le facce tranne due verticali, selezioniamo una delle due (modalità _polygon_), eseguiamo una operazione _bevel_ per dare la forma desiderata, e aggiungiamo un suppost loop come mostrato.

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/12_a.PNG) ![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/12_b.PNG) ![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/12_c.PNG)

Attiviamo l'_angle snap_ e modifichiamo l'ampiezza dell'angolo a 15°. Procediamo dunque premendo **E** per ruotare, e tenendo premuto **Shift** trasciniamo l'oggetto per far comparire la finestra _clone options_, e ci assicuriamo che siano elezionate le opzioni mostrate nell'immagine sottostante per clonarlo 23 volte. 

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/13_angle%20snap.PNG?raw=true) ![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/13_copia.PNG) ![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/13_copia%2023%20volte.PNG)

In modalità _border_ selezioniamo i due buchi e li riempiamo con _cap_. Dopodichè procediamo aggiungendo due support edges in alto e in basso con _swift loop_.

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/14_cap%20e%20support%20loops.PNG)

> Nel caso in cui l'operazione _cap_ non vada a buon fine, procediamo selezionando tutti i vertici e utilizziamo _weld_, partendo da un valore basso ed aumentandolo mano a mano fino a poco prima di cambiare la forma del solido, per unire i vertici che stanno creando problemi.

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/14_problema%20risolto.PNG)

Dopo aver selezionato la faccia superiore, andiamo a rendere più complessa la geometria della parte superiore del tappo con _inset_.

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/15_inset.PNG) 

Applichiamo il modifier _turbosmooth_ dando due iterazioni.

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/16_turbosmooth.PNG)

Non resta che posizionare e scalare adeguatamente il tappo, avendo cura di eliminarne la vecchia versione e di unire le due parti con _attach_.

![](https://github.com/federicapiazzi/labmod17_ex1/blob/master/img/tutorial/40_finale.PNG)

## Fine.

💃💃💃