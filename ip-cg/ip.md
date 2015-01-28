### Notes
* **General agenda**: wikify *all* the things — ankify a subset
* [i] = on slide i
* ^α^ = Anki card for this exists


# ^α^Human vision and image basics
* [3] ^α^Cones/Zäpfchen (color vision), rods/Stäbchen (gray, high sensitivity)
* [4] in der Retina findet bereits analoge Vorverarbeitung statt (z.B. Datenreduktion)
* [5] ^α^"Gabor filter" auf bestimmt Ausrichtung/Orientierung/Winkel getuned (Sinus-Schwingung mit Gauß-Filter)
* [8] ^α^Beispiel Lochkamera, Projektionsgleichung: $x=f\frac{X}{Z}$ &nbsp; $y=f\frac{Y}{Z}$, $f$ = focal length, Tiefe geht verloren
* [11] ^α^Bilrepräsentation, als **kontinuierliche** Funktion: $I:(\Omega\subset\mathbb{R}^2)\to\mathbb{R}$
    * $\Omega$ = image domain
    * kontinuierliche 3D-Welt projiziert Licht auf 2D-Oberfläche
    * CCD-Chip summiert (integriert) Werte auf Raster auf -> **discrete**, sampled image
* [12] Sampling/Diskretisierung (Integration s.o.):
    * intensities on pixel grid: $\{I_{ij}|i=1,..N;j=1,..M\}$
    * sampling grid size (Gitterweite): $h=h_x=h_y$
* [14] ^α^Vorteile kontinuierlicher/diskreter Modellierung:
    * +k: Welt ist so
    * +k: Grenz-/Idealfall von d
    * **+k: rotational invariance**, exakte Konturenlänge
    * +d: Sensorwerte sind so
    * +d: Modell näher an Implementierung
* [15] Wichtige Begriffe:
    * image resolution: wie viele Pixel stehen für die Bildrepresentation zur Verfügung
    * ^α^downsampling: reduziert Anzahl der Gitterpunkte
        * fixed image size: Bild bleibt gleich groß, wird pixeliger ("Pixel werden größer")
        * fixed grid size: Bild wird mit Gitter kleiner
        * -> daten in beiden Fällen gleich, nur Darstellung verschieden
    * ^α^upsampling: mehr Gitterpunkte (aber nicht mehr Information)
* [16] ^α^Aliasing und Moiré effect:
    * **Fourier transform**: image function represented by its frequency components (Zerlegung in Frequenzen, Funktion als Summe von Sin- und Cos-Schwingungen mit versch. Frequenzen)
    * Nyquist frequency: kleinste Frequenz, die mit diskretem Signal noch dargestellt werden kann
    * Aliasing: Treppchen
    * Moiré effect: überlagerte Frequenzen (Streifenmuster-Bsp, neue Frequenzen (Muster), etc.)
* [17] ^α^Nyquist-Shannon theorem: sampling rate = 2*bandwidth of input signal
    * bandwidth = maximum frequency
    * reduction of bandwidth by smoothing -> smoothing before downsampling
* [18] ^α^Downsampling:
    * Decanting operator ("Umfüll-Operator"), Sample-Werte werden "umgefüllt" (ist **spearable**, kann "in 1D" ausgeführt werden -> für X- und Y-Richtung separat)
* [19] ^α^Upsampling:
    * bilinear interpolation: gewichtetes Mittel von benachbarten Pixeln
        * "benachbart" im Sinne von den (max. 4) alten Pixel, die ein neues (kleineres) bedecken
        * 4 "nachbarn" $\frac{A|B}{C|D}$
            * schritt 1: zwei gew. Mittel in x-Richtung berechnen: A+B, C+D
            * schritt 2: ein gew. Mittel in y-Richtung berechnen: (AB)+(CD)
        * sehr allgemeines Konzept
* [20] ^α^Quantisierung:
    * Diskretisierung der Co-Domäne: $\mathbb{R}\mapsto\{1,..,N\}$
    * Pixelwerte (z.B. Grauwerte) werden idR nicht als float-Werte abgespeichert
    * VL befasst sich nicht mit Quantisierung. Pixelwerte $I(x,y)$ sind float und zw. 0 und 255

# Noise, basic operations and filters
* [2] statt noise entfernen wird in computer vision oft noise mit modelliert (modell kann mit noise umgehen)
* [3] Noise (Grauwerte): $I_{ij}=I^*_{ij}+n_{ij}$, Messung = echtes Bild (auch: ground truth) + Rauschen
    * VL behandelt ausschließlich Gaussian noise (tritt auf bei CCD-Kameras)
* [4] Gaussian distribution/noise:
    * $G_\sigma(x)=\frac{1}{\sqrt{2\pi\sigma^2}}exp(-\frac{(x-\mu)^2}{2\sigma^2})$
        * $\sigma$ = standard deviation / Standardabweichung
        * $\mu$ = mean / Mittelwert — **usually zero-mean! $\mu=0$**
        * Intervall $\mu\pm\sigma$: 68%, $\mu\pm 2\sigma$: 95,5%, $\mu\pm 3\sigma$: 99,7% aller Werte
* [6-8] Andere Rauscharten: multiplikativ (log-Trick), impulse, salt-and-pepper, uniform
* [9] [P]SNR ([peak] signal-to-noise ratio)
    * basiert auf: variance of image vs. variance of noise
        * Varianz = "wie sehr streuen die Werte", definiert als $\sigma^2$
    * variance of image: $\sigma^2_I=\frac{\sum_i (I^*_i-\mu)^2}{N}$\
-> für jedes Pixel quadrierte Distanz zum mittleren Grauwert, Summe dann durch Anzahl Pixel
    * variance of noise: $\sigma^2_n=\frac{\sum_i (I^*_i-I_i)^2}{N}$\
-> für jedes Pixel quadrierte Distanz von ground truth und Messwert, ...
    * SNR = $10log_{10}(\frac{\sigma^2_I}{\sigma^2_n})$, Signalvarianz durch Noisevarianz
    * **P**SNR = $10log_{10}(\frac{N*(maxdist)^2}{\sigma^2_n})$, "Peak Signal" durch Noisevarianz
        * maxdist = höchster - niedrigster Grauwert im Bild
        * Einheit: dB (decibel)
        * hoher PSNR-Wert = wenig noise (∞=kein Rauschen, Wert kann negativ werden)
        * Bsp.: $\sigma^2_n=10$, PSNR=28, minimales Rauschen sichtbar; $\sigma^2_n=200$, PSNR=7.6, extremes Rauschen — Wert hängt aber (obvly) von Kontrast des Bildes ab
* [11] point operations:
    * $u_{ij}=f(I_{ij})$, auf jedes Pixel wird einzeln eine Fkt angewandt
    * clipping kann nötig werden
    * Bsp:
        * brightness: Wert addieren
        * contrast: Wert multiplizieren
        * [12] gamma correction: something fancy with a $\frac{1}{\gamma}$ exponent
* [14] (point op:) grauwertverteilung: histogramm -> histogram equalization
* [15] (point op:) difference image
    * $I_{\Delta}=|I_1-I_2|$
    * [16] background substraction (spezialfall von diff image)
* [17] Linear filters, convolution:
    * filter: *take neighboring pixels into account*, kommen aus der signalverarbeitung
    * **convolution theorem**: $\mathcal{F}(f)\cdot\mathcal{F}(h)=\mathcal{F}(f\ast h)$
        * links: fourier(signal) multipliziert mit fourier(filter)
        * rechts: filter im ortsbereich modelliert und mit signal gefaltet
        * dadurch: keine Frequenzanalyse auf Signal nötig, Operation im Ortsbereich (spatial domain) möglich
    * image processing filter *nicht* in fourier domain weil
        * lokale information wichtig (nur bei lokaler analyse möglich)
        * randbedingungen einfacher zu handlen
        * filter können einfacher auf nicht-lineare filter erweitert werden
* [18] Convolution / Faltung:
    * convolution with *static* filter $h$ is a **linear operation**
    * ^α^Faltung $(f\ast g)(x)$ ist anschaulich formuliert ein gewichteter Mittelwert von $f$, Gewichtung gegeben durch $g$
    * Eingenschaftung einer Faltung:
        * linearity (signale addieren dann falten = signale falten dann addieren)
        * shift invariance (signal kann vor/nach faltung verschoben werden)
        * commutativity (f\*g = g\*f)
        * associativity (klammern egal)
    * [19] im diskreten statt kontinuierlichen: Summe statt Integal
        * *kann* separierbar seinm muss aber nicht, testbar mit dirac distribution
        * computational complexity *nicht* separierbar: $O(NMnm)$
        * computational complexity separierbar: $O(NM(n+m))$
* [20] Gaussian filtering
    * Gaussian kernel
    * ist separable
    * Filter-Maske idR basierend auf Sampling von $3\sigma$-Interval der Gauss-Fkt
    * computational complexity: $O(NM\sigma)$ -> größere Maske, höhere Laufzeit
    * Implementierung von Filtern im Fourier-Bereich lohnt sich idR nur bei nicht separierbaren Filtern
* [22] Boundary conditions
    * image domain boundaries denoted as $\partial\Omega$
    * types of boundary conditions:
        * Dirichlet: alles außerhalb = 0
        * Homogeneous Neumann:
            * nicht Pixel*wert* wird auf 0 gesetzt sondern dessen gerichtete Ableitung (in Normalrichtung)
            * mittler Grau-/Farbwert im Bild bleibt gleich
            * kann erreicht werden, indem Bild am Rand gespiegelt wird
            * $\frac{\partial I}{\partial n}(x,y)=0$ $(x,y)\in\partial\Omega$
                * $\partial\Omega$ -> Pixel "auf der Kante" (aber: Kanten"breite"? nur ein Pixel->Grauwertbedingung sinnfrei)
                * $\frac{\partial I}{\partial n}:=n^\top\nabla I$ -> dot product, $n^\top$ "selektiert" ensprechende Komponente (x oder y) von Gradient $\nabla I$
* [25] Box filter
    * -result not as smooth
    * -not rotationally invariant
    * +mouch more efficient (Summen müssen nur einmal berechnet werden, pro Schritt ("Weiterschieben") +rechts dazu, -links weg)
    * computational complexity: $O(NM)$, unhabhängig von $\sigma$
    * [27] successive convolution -> wird gauss kernel ähnlicher (weil central limit theorem)
* [29] Recursive filter (auch: Deriche filter)
    * recursively propagate information in both directions of the signal
    * [30] computational complexity: $O(NM)$, unhabhängig von $\alpha$ (relation: $\alpha\cdot\sigma=\frac{5}{2\sqrt{\pi}}$)
    * separable and rotationally invariant
    * impossible to implement Neumann boundary conditions
* [32] derivative filters (ableitungsfilter)
    * motivation: "man möchte rausfinden wo im bild sich was ändert"
    * in kontinuierlichen Fkt: Änderung = Ableitung
    * bei multidimensionalen Fkt: Gradient $\nabla I=(\frac{\partial I}{\partial x},\frac{\partial I}{\partial y})^\top$
        * verkürzte Schreibweise: $\nabla I=(I_x,I_y)^\top$
            * $I_x$ = Ableitung in x-Richtung, $I_y$ Ableitung in y-Richtung
        * Wiki article on [$\nabla$-operator](https://en.wikipedia.org/wiki/Del)
* [33] Gaussian derivative
    * motivation: deravative filter diskret implementieren
    * "stufen" sind nicht ableitbar, daher: stufe glätten (gauss), dann differenzierbar
    * da Faltung kommutativ: Ableitung auf Gauss-Filter berechnen, dann mit Bild falten
    * std mask for first derivative is (-1/2, 0, 1/2), called central difference
* [34] Higher order derivatives
    * Anwendungsbsp.: Laplace-Filter, für edge detection (edges bei 0-Werten)
        * alternativ zur ed: gradient magnitude (based of first derivatives)

# Energy Minimization
* [2] optimization problem
    * $E(x)=A_1(x)+...+A_n(x)$
    * $E(x)$ often called *energy*
    * solve for $x^*=argmin_xE(X)$ (nach optimalem $x$ lösen, sodass Energie minimal ist
* [3] Beispiel: image denoising
    * $E_D(u_{i,j})$ input- und output-Bild sollen ähnlich sein -> Grauwertdifferenz für jedes Pixel, dann summieren
    * $E_S(u_{i,j})$ output soll glatt sein -> benachbarte Pixel ähnlich
    * $E_S+\alpha E_D$ Summe beider Energien (mit Gewichtungsparameter) errechnen
* [4] Vorteile von Energy Minimization
    * global approach: alle pixel werden *gemeinsam* optimiert 
    * theoretischer Aspekt der **Konvexität** -> wenn Energiefunktion konvex hat Problem eindeutige Lösung und kann mit Standardansätzen (gemütlich) gelöst werden
* [5] Vorteile von Energy Minimization
    * formalizing the assumptions is rather ad-hoc
    * Wahl von Gewichtungsparameter nicht einfach
    * globale Optimierung ist schwer
* [6] image denoising als energy minimization
    * minimum von energiefunktion wird gesucht -> minimum: ableitung=0
    * Funktion hat nicht eine Variable sondern einen Vektor von Variablen (eine V pro Pixel)
        * -> Ableitung nach Vektor = partielle Ableitungen von der Energie
        * -> alle diese partellen Ableitungen müssel =0 sein
        * TODO: partielle Ableitung verstehen
            * Veranschaulichung in 2D: Ableitung nicht nur ein Wert sondern Vektor. (Änderungsrichtung + Intensität (Betrag)?)
    * Randbehandlung hier von selbst schon abgedeckt
    * [7,8] für jedes Pixel $u_{ij}$ eine (lineare) Gleichung -> als LGS aufstellbar -> $N\times N$ matrix für $N$ Pixel
    * Matix nur aus main diagonal + 4 off-diagonals (4 Nachbarn des Pixels) -> sparse
    * Matrix ist *positive definite* -> daher invertierbar
* [9] Convexity
    * wenn Fkt convex: globales Minimum bei Ableitung = 0
    * wenn Fkt nicht convex: auch bei lokalen Minima Abl. = 0 (globale Minimierung meist unmöglich)
* [10] Def convexity
    * ^α^Funktionswert immer kleiner gleich Verbindung zweier Punkte auf der Kurve
* [11] *Theorem: Jede lineare Kombination konvexer Fkt ist auch konvex*
* [12,13] Sparse LGS lösen:
    * **Jacobi method** (iterative solver)
        * converges if the matrix is strictly diagonal dominant
        * Funktionsweise: zerlege Matrix in $A=D+M$, Diagonale + Nebenanteile
        * LGS: $Ax=b$&emsp;$\Leftrightarrow$&emsp;$(D+M)x=b$&emsp;$\Leftrightarrow$&emsp;$Dx=b-Mx$
            * Da $D$ Diagonale ist kann es leicht invertiert werden
            * Es ergibt sich Iterationsvorschrift $x^{k+1}=D^{-1}(b-Mx^k)$ für beliebigen Startwer $x^0$ (Superscript hier komischerweise Iterationsindex)
            * iterieren bis *residual* $r^k:=Ax^k-b$ vorgegebenen Wert unterschreitet
                * $Ax^k$ sollte eig. $=b$ sein, uns reicht aber ein Annäherungswert
            * oder iterieren bis Unterschied zwischen Interationsschritten sehr klein (residual idR aber besser)
        * [14]Vor-/Nachteile
            * +einfach, parallelisierbar, wenige Voraussätzungen für Matrix
            * -sehr langsam, Konvergenz erst für $k\to\infty$, Berechnung nicht *in-place*
    * [15] **Gauß-Seidel method**
        * wie Jacobi, nur zerlege Nebenanteile $M$ in lower $L$ und upper $U$ "Dreieck".
        * Iterationsvorschrift $x^{k+1}=D^{-1}(b-{\color{red}{Lx^{k+1}-Ux^k}})$
            * für interen Part sind neue (Grau-)Werte schon berechnet, daher verwenden wir diese
        * in-place computation
        * Recursive propagation of information -> faster, aber schlechter parallelisierbar
        * [16] **Successive over-relaxation (SOR)**: Gauß-Seidel in "übertrieben", neue Werte werden stärke gewichtet. Parameter $0<\omega<2$. (Gut oft nahe 2, 0=Gauß-Seidel, ab 2->konvergiert nicht)
    * [17] **Conjugate gradient (CG)**
        * konvergiert nach fester Anzahl von Iterationen
        * Theoriebasis: zwei Vektoren $u$ und $v$ $\neq 0$ sind *conjugate* (="orthogonal") bezüglich einer Matrix $A$ wenn das *inner product* (Skalarprodukt+Matrix drin): $\langle u,v\rangle_A:=u^\top Av=0$
        * $n$ conjugate vectors $\{p_k\}$ spannen Basis $\mathbb{R}^n$ um optimale Lösung $x^*$ darzustellen
        * $n$ Pixel -> $n$-dimensionale Basis -> Lösung als Linearkombination von $n$ Basisvektoren darstellbar: $x^*=\alpha_1p_1+...+a_np_n$
        * Koeffizienten $\alpha_k$ berechenbar durch (lustiges Formelfoo mit $Ax=b$, dann:) $\alpha_k=\frac{p_k^\top b}{p_k^\top Ap_k}$ -> nur $n$ Berechnungen nötig
        * für gute (nicht optimale) Lösung nicht alle $p_k$ nötig, Lösung lässt sich ggf schon mit wenigen gut darstellen
        * [18] gutes $\{p_k\}$ wählen: iteratively assembling the basis
            * was mit residual und gradient
            * schritt für schritt basisvektor mit seinem koeffizienten berechenen
        * bis residual klein
        * [19] idR will man *nicht* alle $n$ Iterationen durchmachen
        * condition number of $A$ = largest vs. smalles eigenvalue
    * [20] **Multigrid methods**
        * obige lineare solver: only act locally
        * Idee: stelle Bild/Problem auf groberer Skala dar -> Informationsaustausch zwischen weit voneinander entfernten Punkten wird schneller
        * Idee: gröberes Problem nehmen (z.B. mit SOR), Lösug davon als Initialisierung verwenden, Problem verfeinern
        * [21] Unidirectional (cascadic) multigrid
            * einfach Bild runtersamplen
        * [22] Correcting (bidirectional) multi-grid
            * nicht Bilder wird runtergesampled sondern die Matrix/der Fehler
            * V- und W-Cycles
        * [24] Full multigrid
            * Kombo aus obigen beiden
* [25] we were considering problems with continuous variables, segmentation and matching problems usually lead to integer problems = combinatorial problems