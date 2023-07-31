
### Navigation Graph

![NavGraph](https://github.com/MoritzMusel/appdev-ss23-gr1/assets/62890716/b5700687-5fd9-40ce-9ec2-1ff1319cd6d6)


Der Navigation Graph beinhaltet den Loading-Screen, den Hauptmenü-Screen, das Singleplayer-Fragment, das den GameOver-Screen mit Score nach dem Singleplayer, das About Fragment, das Score Fragment, das Multiplayer-Menü, den MultiplayerGame-Screen und den MultiplayerGameOver-Screen.
Navigation:
Der Loading-Sceen leitet den Spieler automatisch nach drei Sekunden zum Hauptmenü weiter.
Dort kann der Spieler entweder mit „About“ die Projektwebseite der App aufrufen, den Highscore im Singleplayer einsehen, ein Singleplayer-Spiel starten oder in das Multiplayer-Menü gelangen.
Einmal am Hauptmenü angekommen, kann der Spieler nicht mehr auf den Loading-Screen zurück.
Im Multiplayer kann der Spieler den Namen der Schlange definieren und anschließend ein Match suchen.

**Genaue Navigationsrichtlinien:**
* Smartphone <-> Loading Screen -> Hauptmenü
* Hauptmenü <-> About
* Hauptmenü <-> Highscore
* Hauptmenü <-> Singleplayer -> Singleplayer GameOver -> Hauptmenü
* Hauptmenü <-> Multiplayermenü -> MultiplayerGame -> Hauptmenü oder Multiplayer GameOver -> Hauptmenü

Diese Navigationsrichtlinien greifen auch, wenn der Back-Button des Smartphones verwendet wird.

### Theme & Styles
Als Theme wurde standardmäßig ein Dark-Theme ohne ActionBar definiert.
Die gesamte App läuft im Landscape Format.
Für die Buttons wurde ein eigner Background in button_bg.xml definiert.
Buttons werden von grau bis zu schwarz verlaufend dargestellt.
Für die Schrift in der App wurde ein Pixel-Art-Font gesucht und implementiert.

### Backgroundmusik
Im Singleplayer, sowie im Multiplayer wurde royalty free Musik eingefügt.
Die Backgroundmusik wird mittels des Mediaplayers in Android in einer Schleife wiedergegeben.
Werden die Screens verlassen, wird die Ressource des Mediaplayers wieder freigegeben.

### Loading-Animations
Im Loading-Screen und im Multiplayer-Menü, wenn nach einem zweiten Spieler gesucht wird, werden Animationen gezeigt.
Diese Animationen wurden stammen von der Webseite „Lottiefiles“ und wurden mittels LottieAnimationViews implementiert.
Die Animationen liegen als JSON-Datei vor.

### Transition-Animations
Zwischen den Screens wurden Fade-In und Fade-Out Transition-Animations implementiert.
Bei den Übergangen im Singleplayer-Game-Screen, wie auch im Multiplayer-Game-Screen wurden bewusst keine Übergangsanimationen eingesetzt.
Diese Animationen werden auch abgespielt, wenn der Back-Button gepresst wird.

