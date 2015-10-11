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

La funzione `setup()` 
La funzione `draw()`
 
### Diamoci una  dimensione

```processing
void setup() {
    size(480, 640);
}

void draw() {
}
```

### Cosa farò da grande: il Pittore o il Regista

```processing
void setup() {
    size(480, 640);
    noLoop();
}

void draw() {
}
```


### Disegniamo qualcosa

```processing
void setup() {
    size(480, 640);
    noLoop();
}

void draw() {

    ellipse(0, 0, 300, 300);
}
```

### Cambiamo punto di vista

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

### Rifiniamo i dettagli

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

### Prendiamo le misure



### Aggiungiamo un tocco di colore

### Salviamo il tutto

### Mettiamoci la nostra firma