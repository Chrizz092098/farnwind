# Farnwind – Änderungsprotokoll

## Die sieben Tempel

Dieser Build erweitert [576176f](https://github.com/Chrizz092098/farnwind/commit/576176f10b70e036d4758c4a0b63ca56b3c37ca0) um sieben Dungeons, neue Siedlungen, Magie und ein überarbeitetes Kampfsystem.

Öffne `index.html` in einem Browser mit WebGL 2. Über **Alle Regionen ausprobieren** gelangst du in eine Proberunde mit 100 Rubinen, Schwert und Schild. Sie speichert keinen Fortschritt. Im Reisebuch **G** kannst du einzelne Bosse und den Maskenball direkt ausprobieren.

### Dungeons und Questreihen

**L** öffnet die Aufträge mit Briefen, Etappen und Zielmarkierungen. Jede Reihe endet mit einem Bosskampf. Jeder Sieg erhöht die maximale Magie um fünf Punkte, von 100 auf insgesamt 135. Hol nach dem Sieg den Schatz am Nordtor oder den Herzcontainer in der Arena ab.

| Dungeon | Questreihe | Endboss | Schatz |
| --- | --- | --- | --- |
| Windtempel | Der gestohlene Atem | Sturmfalke Avar | Windflöte |
| Wurzeltempel | Dornen über Moosheim | Dornreiter | Enterhaken und Herzcontainer |
| Verlorene Zitadelle | Die letzte Wache | Bronzekoloss | Legendäre Rüstung |
| Eispalast | Unter ewigem Eis | Eiskönigin Sira | Froststiefel |
| Gluttempel | Das Herz der Schmiede | Aschewächter | Herzcontainer |
| Versunkener Tempel | Der versunkene Chor | Tiefenkrake | Taucherrüstung |
| Schattentempel | Lichter für die Toten | Nachtfalter Noctis | Geisterlaterne |

- Am Bernsteintor führt eine offene Felshöhle in den Gluttempel. Windweiser, Aufwind, Klangrätsel, heiße Roste und das Glutsiegel führen in die Schmiedekammer. Der Sieg öffnet den Rückweg zur Windglocke.
- Der Wurzeltempel liegt an einem bewachsenen Waldportal außerhalb des Dorfes. Im letzten Raum greift der Dornreiter zu Pferd an.
- Die Windflöte **F** steuert über vier Lieder Tageszeit, Wetter, Geistersicht und Wind. Das Lied der Erinnerung öffnet am mittleren Grab den Schattentempel. Der Enterhaken **X** erreicht goldene Ringe und versteckte Plattformen.

### Welt und Bewohner

- **Schimmerkai am Sternensee** hat einen Steg, fünf begehbare Häuser, Werkstätten und zwölf Aufträge. Sammle Materialien, repariere Fischernetze, liefere Waren, bekämpfe Küstengegner und entzünde die Hafenlaternen.
- Angeln, vier Fischarten, Fangrekorde, ein Angelwettbewerb, Grabkammern und Seelenlichter ergänzen die Erkundung.
- **Schloss Morgenrot** umfasst Vorstadt, Innenhof, große Halle, Thronsaal, Küche, Wachsaal, Bibliothek, Keller und Siegelgruft. Die Verlorene Zitadelle liegt im westlichen Hof. Fünf Hofaufträge verbinden das Schloss mit der Umgebung, darunter die Lieferung von Nick Ziesels Festbrot.
- Waffenladen, Apotheke und Reisebedarf verkaufen Ausrüstung, Tränke und Bomben.
- Der optionale **Samtsalon für Erwachsene** im westlichen Kellerflügel hat ein Seilatelier, einen Ruheraum und vier Aufträge. Beim Maskenball tanzen neun Paare, zwölf Gäste klatschen dazu. Vesper wiederholt die Kamerafahrt auf Wunsch.

### Kampf und Magie

| Taste | Funktion |
| --- | --- |
| J oder Linksklick | Angreifen und Kombos fortsetzen |
| Q | Gegner anvisieren oder lösen |
| K | Blocken und im richtigen Moment parieren, dann mit J kontern |
| A, D oder S mit Leertaste | Bei anvisiertem Ziel ausweichen |
| 1 | Feuerball mit Flächenschaden für 30 Magiepunkte |
| 2 | Frostpfeil für 18 Magiepunkte, friert normale Gegner kurz ein und verlängert das Angriffsfenster bei Bossen |
| I und R | Ausrüstung wechseln bzw. Waffe ziehen oder wegstecken |

Die blaue Magieleiste regeneriert sich nach einer kurzen Pause. Rurik verkauft die schnelle Falkenlanze für 18 Rubine und die Greifenaxt für 32 Rubine. Die Axt durchbricht die Deckung von Panzerkrabben. Wölfe, Sturmlichter und Panzerkrabben haben eigene Bewegungs- und Angriffsmuster.

### Grafik, Kamera und Fehlerbehebungen

- Held, Gesicht, Haare, Ohren, Mütze, Körper und Kleidung wurden überarbeitet. Neue Bewegungsabläufe zeigen Kombos, Zaubergesten und Waffeneffekte.
- Beim Hochhalten von Truhenfunden und Herzcontainern schwenkt die Kamera vor den Helden. Der Gluttempel erhielt neue Fels-, Lava- und Gewölbedetails.
- Die unsichtbare Kollision in der Mitte des Gluttempels ist behoben. Auf dem Riffpfad markieren goldene Felsen sichere Rücksetzpunkte. Die Flut wird angekündigt.
- Bosslebenspunkte, Warnzeiten und Angriffsfenster wurden abgestimmt. Frost verlängert jedes Angriffsfenster höchstens einmal. Relikte füllen die Herzen wieder auf.
- Die Armbewegungen der Figuren und das Anlegen von Waffen nutzen getrennte Funktionen. Torpfosten verdecken die Bosskamera seltener.

### Spielstände und Prüfung

Spielstände liegen lokal im Browser. Ein GitHub-Update überträgt sie nicht zwischen PCs. Bereits erhaltene Relikte zählen für die neuen Questreihen. Für bestehende lokale Spielstände empfiehlt sich derselbe Browser mit demselben Profil und Dateipfad.

Automatisierte Browserdurchläufe prüften alle sieben Eingänge, Rätsel, Kämpfe, Belohnungen und Ausgänge. Die Tests nutzten freigeschaltete Reiseziele. Nach dem Neuladen waren sechs Relikte, beide Herzcontainer und 135 maximale Magiepunkte vorhanden. Weitere Durchläufe prüften Schwert und Magie getrennt sowie den Wurzeltempel vor Erhalt der Windflöte.
