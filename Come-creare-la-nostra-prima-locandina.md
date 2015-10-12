### Per iniziare
In questo capitolo vedremo come creare una locandina utilizzando Processing.
Seguiremo, passo per passo, tutte le operazioni necessarie per creare la locandina de **"Il Signore degli Anelli** (The Lord of the Rings, TBV).

Il risultato finale sarà (più o meno) questo:

<img src="https://raw.githubusercontent.com/mad4j/book-mdpc/gh-pages/snaps/step08.png" width="120px" title="Il Signore degli Anelli">

Questo capitolo faremo riferimento a **OpenProcessing**, ma le stesse operazioni possono essere facilmente ripetute utilizzando l'ambiente di sviluppo ufficiale di **Processing**.

### Prepariamo il piano di lavoro
Come ogni attività __fai da te__ che si rispetti, iniziamo con il ripulire il piano di lavoro.
Andiamo sulla pagina principale di [OpenProcessing](http://www.openprocessing.org/) e selezioniamo il collegamento [Create a new sketch](http://www.openprocessing.org/sketch/create).
Sulla tastiera, premiamo **CTRL-A** e poi **Canc** per cancellare il programma di esempio.

Adesso abbiamo il campo libero per inserire il nostro capolavoro.

### Tiriamo fuori lo scheletro dall'armadio
Nella finestra di scrittura, inseriamo la struttura principale del nostro programma.

```processing
void setup() {
}

void draw() {
}
```

Premiamo il pulsante **Run** per ottenere il seguente risultato:

<img src="https://raw.githubusercontent.com/mad4j/book-mdpc/gh-pages/snaps/step01.png" width="120px" title="Step 1">

Il nostro programma è composto da due funzioni principali.
* la funzione `setup()` che conterrà le istruzioni necessarie per preparare l'area di disegno. 
* la funzione `draw()` che, invece, conterrà le istruzioni per il disegno vero e proprio.
 
### Pensiamo un po' più in grande
L'area di lavoro presentata ha una dimensione predefinita di 100 per 100 punti (pixles).
Estendiamo il nostro programma per avere una area di disegno più ampia di 640x480 pixels.

```processing
void setup() {
    size(480, 640);
}

void draw() {
}
```

Premendo ancora il pulsante **Run** otteniamo questa nuova immagine:

<img src="https://raw.githubusercontent.com/mad4j/book-mdpc/gh-pages/snaps/step02.png" width="120px" title="Step 2">

### Cosa farò da grande: il Pittore o il Regista

```processing
void setup() {
    size(480, 640);
    noLoop();
}

void draw() {
}
```

<img src="https://raw.githubusercontent.com/mad4j/book-mdpc/gh-pages/snaps/step03.png" width="120px" title="">

### Disegniamo qualcosa

```processing
void setup() {
    size(480, 640);
    noLoop();
}

void draw() {

    ellipse(0, 0, 200, 200);
}
```

<img src="https://raw.githubusercontent.com/mad4j/book-mdpc/gh-pages/snaps/step04.png" width="120px" title="">

### Cambiamo punto di vista

```processing
void setup() {
    size(480, 640);
    noLoop();
}

void draw() {

    translate(width/2.0, height/2.0);

    ellipse(0, 0, 200, 200);
}
```

<img src="https://raw.githubusercontent.com/mad4j/book-mdpc/gh-pages/snaps/step05.png" width="120px" title="">

### Prendiamo le misure

```processing
void setup() {
    size(480, 640);
    noLoop();
}

void draw() {

    translate(width/2.0, height/2.0);

    float s = 0.6 * min(width, height);
    ellipse(0, 0, s, s);
}
```

<img src="https://raw.githubusercontent.com/mad4j/book-mdpc/gh-pages/snaps/step06.png" width="120px" title="">

### Forgiamo l'Unico Anello

```processing
void setup() {
    size(480, 640);
    noLoop();
}

void draw() {

    translate(width/2.0, height/2.0);

    float s = 0.6 * min(width, height);

    noFill();
    strokeWeight(0.15*s);

    ellipse(0, 0, s, s);
}
```

<img src="https://raw.githubusercontent.com/mad4j/book-mdpc/gh-pages/snaps/step07.png" width="120px" title="">

### Aggiungiamo un tocco di colore

```processing

void setup() {
    size(480, 640);
    noLoop();
}

void draw() {

    translate(width/2.0, height/2.0);

    float s = 0.6 * min(width, height);

    background(43, 61, 38);
    stroke(243, 220, 0);

    noFill();
    strokeWeight(0.15*s);

    ellipse(0, 0, s, s);
}
```

<img src="https://raw.githubusercontent.com/mad4j/book-mdpc/gh-pages/snaps/step08.png" width="120px" title="">

### Salviamo il tutto

```processing

void setup() {
    size(480, 640);
    noLoop();
}

void draw() {

    translate(width/2.0, height/2.0);

    float s = 0.6 * min(width, height);

    background(43, 61, 38);
    stroke(243, 220, 0);

    noFill();
    strokeWeight(0.15*s);

    ellipse(0, 0, s, s);
    
    save("the-lord-of-the-rings.png");
}
```

### Rifiniamo qualche dettaglio

```processing

final color PAPER = color(45, 60, 40);
final color INK = color(245, 220, 0);

void setup() {
    size(480, 640);
    noLoop();
}

void draw() {

    translate(width/2.0, height/2.0);

    float s = 0.6 * min(width, height);

    background(PAPER);
    stroke(INK);

    noFill();
    strokeWeight(0.15*s);

    ellipse(0, 0, s, s);
    
    save("the-lord-of-the-rings.png");
}
```


### Mettiamoci una firma sopra


```processing

// Manuale di Programmazione Cinematografica
// Daniele Olmisani, 2015

// The Lord of the Rings

final color PAPER = color(45, 60, 40);
final color INK = color(245, 220, 0);

void setup() {
    size(480, 640);
    noLoop();
}

void draw() {

    translate(width/2.0, height/2.0);

    float s = 0.6 * min(width, height);

    background(PAPER);
    stroke(INK);

    noFill();
    strokeWeight(0.15*s);

    ellipse(0, 0, s, s);
    
    save("the-lord-of-the-rings.png");
}
```