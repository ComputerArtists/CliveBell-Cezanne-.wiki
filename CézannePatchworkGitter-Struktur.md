### Cézanne Patchwork / Gitter-Struktur

#### Über Paul Cézanne und seine Patchwork-Technik
Paul Cézanne entwickelte in seinen späteren Jahren eine einzigartige Malweise, die oft als „constructive stroke“ bezeichnet wird. Statt fließender Übergänge zerlegte er die Bildfläche in zahlreiche kleine, facettenartige Farbflächen – sogenannte „patches“.  

Jede dieser Flächen ist ein kurzer, kantiger Pinselstrich oder eine leicht schräg gestellte Farbfläche, die eigene Richtung, Farbnuance und Intensität besitzt. Aus der Ferne verschmelzen sie zu einer stabilen Komposition, aus der Nähe wirken sie wie ein vibrierendes Mosaik. Diese Technik verleiht seinen Stillleben und Landschaften Tiefe, Bewegung und eine fast architektonische Struktur – und gilt als wichtige Vorstufe zum Kubismus.

#### Das Processing-Skript
Das Skript **Cézanne Patchwork** übersetzt genau diese Technik in eine generative, animierte 2D-Komposition:

- Die gesamte Bildfläche wird in ein feines **Gitter** unterteilt (standardmäßig 20 × 20 Zellen, leicht anpassbar).  
- Jede Zelle wird individuell mit einfachen Formen gefüllt:  
  – Rechtecke für kantige, pastose Pinselstriche  
  – Ellipsen für weichere, abgerundete Akzente  
  – Oder eine Mischung aus beidem (Schachbrett-Muster)  

- Die Farben stammen aus einer gedämpften, authentischen **Cézanne-Palette** im HSB-Modus: Blau-, Violett- und Grüntöne mit warmer Grundstimmung, moduliert durch Perlin-Noise für organische Variationen.  
- Über die Zeit „atmet“ das Bild: Ein sanfter Noise-Offset lässt Farben und Helligkeiten langsam wandern, als würde weiches Licht über die Fläche gleiten.

#### Interaktive Steuerung
- **Maus X** → Geschwindigkeit der Farbverschiebung  
- **Maus Y** → Größe der Flächen (von eng bis leicht überlappend)  
- **Taste 1** → Nur Rechtecke  
- **Taste 2** → Nur Ellipsen  
- **Taste 3** → Mischung  
- **Taste s** → Aktuellen Frame als PNG speichern  

#### Wirkung
Das Ergebnis ist eine beruhigende, meditative Animation – ein abstraktes, digitales Gemälde, das die konstruktive Kraft von Cézannes Pinselstrichen spürbar macht. Aus der Struktur des Gitters entsteht lebendige Malerei, die sich ständig subtil verändert, ohne je unruhig zu wirken. Ein perfektes Beispiel dafür, wie aus einfachen Regeln und Algorithmen eine tief empfundene künstlerische Wirkung entstehen kann.

🖼️🔲

Cezanne: