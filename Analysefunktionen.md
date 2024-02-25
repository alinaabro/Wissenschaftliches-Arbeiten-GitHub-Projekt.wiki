**2(i)** Funktion: `deskriptive_stat()`
Die erste Funktion „deskriptive_stat“, dient der geeigneten deskriptiven Analyse von metrische Variablen im Datensatz. Dabei werden wichtige Werte, wie arithmetisches Mittel, Median, Standartabweichung, Varianz, Minimum, Maximum und Quantile ausgerechnet und geeignet dargestellt. 


**2(ii)** Funktion: `Haeufigkeitstabelle(katVar)`
Diese Funktion generiert eine Häufigkeitstabelle für kategoriale Variablen, die sowohl die absolute Häufigkeit als auch die relative Häufigkeit in Prozent angibt. Zusätzlich wird der Modalwert markiert, falls er "Ja" ist. Darunter wird die normierte empirische Entropie nach Boltzmann ausgegeben, die durch die Formel _B_:= $\frac{1}{log(K)}\sum\limits_{k=1}^K h_k\cdot log(\frac{1}{h_k})$, wobei $h_k$ nicht 0 sein darf. Die empirische Entropie lässt sich so interpretieren, dass ihre Werte zwischen 0 und 1 liegen, wobei der Wert B maximal wird, wenn die Streuung der Merkmalswerte am größten ist, und minimal, wenn keine Streuung vorliegt. Es ist zu beachten, dass fehlende Werte nicht berücksichtigt werden und auch nicht zur Berechnung der relativen Häufigkeit beitragen.


**2(iii)** Funktion: `bivariate_stat()`
Die dritte Funktion „bivariate_stat“, dient der geeigneten bivariate und deskriptiven Analyse zwischen den Zusammenhang von  zwei kategorialen Variablen. Dabei wird eine Kontingenztabelle erstellt und Chiquadrat ausgerechnet. 

**2(iv)** Funktion: `katbinom(x,y, na.rm = FALSE)`
Die vierte Funktion gibt geeignete deskriptive bivariate Statistiken für den
Zusammenhang zwischen einer metrischen und einer dichotomen Variable aus. Hier sind die drei Korrelationsmaße nach Pearson, Spearman 
und für Kendalls Tau für die beiden Merkmale berechnet worden. Die Werte werden mithilfe der in R implementierten Funktion `cor(...)`
berechnet und alle drei Korrelationsmaße werden tabellarisch in einem Data-Frame in R dargestellt. Der Nutzer kann selbst entscheiden, ob
alle Beobachtungen oder nur vollständige Beobachtungen (keine NAs) benutzt werden sollen.

**2(v)** Funktion: `visualisierung(merkmal1, merkmal2, merkmal3, m1name, m2name, m3name)`
Bei der Darstellung 3er kategorialer Merkmale wurde sich hier für die Verwendung eines Mosaikplots entscheiden. Auch wenn dieser für nicht direkt intuitiv zu verstehen ist, so lassen sich mehrere Merkmale mit diesem am anschaulichsten darstellen. Lesbarkeitsprobleme treten hierbei auf wenn kardinale Merkmale verwendet werden welche einen großen Wertebereich annehmen können.


**2(vi)** Funktion: `plot_grouped_histogram <- function(metrVar, katVar, legend_names = NA, data = daten, ...)`
Die Funktion erstellt ein Histogramm von Werten aus `metrVar`, gruppiert nach Werten aus `katVar` (und auch nach fehlenden Werten, wenn diese vorhanden sind). So kann man den Zusammenhang zwischen einer metrischen und einer kategoriellen Variable visualisieren. Es ist dabei nicht empfohlen, die Funktion mit kategoriellen Variablen mit größer Anzahl der Ausprägungen zu verwenden. Man kann mit legend_names selbst die Legendebeschriftungen eingeben, und mit anderen Parametern das Graphiklayout anpassen, z.B. `main = "Zusammenhang zwischen A und B"`.