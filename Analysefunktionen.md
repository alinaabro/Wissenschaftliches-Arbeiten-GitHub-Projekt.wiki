**2(ii)** Funktion: `Haeufigkeitstabelle(katVar)`
Diese Funktion generiert eine Häufigkeitstabelle für kategoriale Variablen, die sowohl die absolute Häufigkeit als auch die relative Häufigkeit in Prozent angibt. Zusätzlich wird der Modalwert markiert, falls er "Ja" ist. Darunter wird die normierte empirische Entropie nach Boltzmann ausgegeben, die durch die Formel _B_:= $\frac{1}{log(K)}\sum\limits_{k=1}^K h_k\cdot log(\frac{1}{h_k})$, wobei $h_k$ nicht 0 sein darf. Die empirische Entropie lässt sich so interpretieren, dass ihre Werte zwischen 0 und 1 liegen, wobei der Wert B maximal wird, wenn die Streuung der Merkmalswerte am größten ist, und minimal, wenn keine Streuung vorliegt. Es ist zu beachten, dass fehlende Werte nicht berücksichtigt werden und auch nicht zur Berechnung der relativen Häufigkeit beitragen.



**2(v)** Funktion: `visualisierung(merkmal1, merkmal2, merkmal3, m1name, m2name, m3name)`
Bei der Darstellung 3er kategorialer Merkmale wurde sich hier für die Verwendung eines Mosaikplots entscheiden. Auch wenn dieser für nicht direkt intuitiv zu verstehen ist, so lassen sich mehrere Merkmale mit diesem am anschaulichsten darstellen. Lesbarkeitsprobleme treten hierbei auf wenn kardinale Merkmale verwendet werden welche einen großen Wertebereich annehmen können.

