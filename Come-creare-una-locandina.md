### Prepariamo il piano di lavoro
Vediamo un po' come creare una affascinante locandina con Processing.

Andiamo sulla pagina principale di [OpenProcessing](http://www.openprocessing.org/) e selezioniamo il collegamento [Create a new sketch](http://www.openprocessing.org/sketch/create).

Premiamo **CTRL-A** e poi **Canc** per cancellare il programma di esempio.

Adesso abbiamo il campo libero per inserire il nostro capolavoro.


### Tiriamo fuori lo scheletro dall'armadio
Nella finestra di editor, inseriamo la struttura principale del nostro programma.
Premiamo il pulsante **Run**

```processing
void setup() {
}

void draw() {
}
```

<img src="https://raw.githubusercontent.com/mad4j/book-mdpc/master/examples/Snaps/step01.png" width="120px" title="">

Il nostro programma sarà composto da due funzioni principali.
La funzione `setup()` conterrà le istruzioni necessarie per preparare l'area di disegno. 
La funzione `draw()`, invece, conterrà le istruzioni per il disegno vero e proprio.
 
### Pensiamo un po' più in grande

```processing
void setup() {
    size(480, 640);
}

void draw() {
}
```

<img src="https://raw.githubusercontent.com/mad4j/book-mdpc/master/examples/Snaps/step02.png" width="120px" title="">

### Cosa farò da grande: il Pittore o il Regista

```processing
void setup() {
    size(480, 640);
    noLoop();
}

void draw() {
}
```

<img src="https://raw.githubusercontent.com/mad4j/book-mdpc/master/examples/Snaps/step03.png" width="120px" title="">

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

<img src="https://raw.githubusercontent.com/mad4j/book-mdpc/master/examples/Snaps/step04.png" width="120px" title="">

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

<img src="https://raw.githubusercontent.com/mad4j/book-mdpc/master/examples/Snaps/step05.png" width="120px" title="">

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

<img src="https://raw.githubusercontent.com/mad4j/book-mdpc/master/examples/Snaps/step06.png" width="120px" title="">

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

<img src="https://raw.githubusercontent.com/mad4j/book-mdpc/master/examples/Snaps/step07.png" width="120px" title="">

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

<img src="https://raw.githubusercontent.com/mad4j/book-mdpc/master/examples/Snaps/step08.png" width="120px" title="">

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
    
    save("test.png");
}
```

### Rifiniamo qualche dettaglio


### Mettiamoci una firma sopra


```processing

// Manuale di Programmazione Cinematografica
// Daniele Olmisani, 2015

// The Lord of the Rings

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
    
    save("test.png");
}
```