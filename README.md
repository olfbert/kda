# Die Klinge der Ahnen

Ein Rollenspiel im Stil von „Das Schwarze Auge: Die Schicksalsklinge“ (MS-DOS, frühe 90er) – mit moderner Steuerung, im Browser.

**Spielen:** https://olfbert.github.io/kda/

- Echte 3D-Welt mit Pixel-Look (VGA-Auflösung, Dithering), Figuren als Sprites
- Steuerung wie in Skyrim/Counter-Strike: WASD, Maus, Echtzeitkampf – auf dem Handy mit Stick und Knöpfen
- Freie Heldenerschaffung, Stufensystem, Söldner zum Anheuern
- Offene Welt mit generierten Dörfern und Dungeons, Startstadt Hjaldorf
- Beute wie in Diablo: 30 Waffen- und 40 Ausrüstungstypen in 9 Materialstufen (Holz, Kupfer, Bronze, Eisen, Stahl, Zwergenstahl, Mondsilber …), zufällige Präfixe und Suffixe (»Präzises Stahlschwert des Affen«), 9 Ausrüstungsplätze
- 36 Klassen-Unikate (Krieger, Barbar, Jäger, Magier) mit eigenen Zaubern, z. B. ein Tarnmantel, der unsichtbar macht
- Questlog mit Belohnungen, Wildtiere, Kräuter und Nester zum Sammeln
- Heldenbogen erklärt jede Eigenschaft und jeden Kampfwert
- Koop für bis zu 4 Spieler per Raum-Code (WebRTC über PeerJS), mit Friendly Fire
- Fünf Landschaften (Wiese, Blumenwiese, Heide, Steppe, Schneefeld), Hügel, Ruinen, Steinkreise

## Eigene Sprites

`sprites.png` enthält alle NPCs, Söldner, Monster und Tiere (Figuren 16×32 Pixel: vorne, Seite, hinten je 3 Laufphasen; Monster in Feldern zu 48×48). Datei bemalen, hier wieder hochladen – das Spiel lädt sie beim Start und übernimmt nur die veränderten Figuren. `sprites-vorlage.png` zeigt, wo welche Figur liegt.

Eine einzelne HTML-Datei, Three.js und PeerJS kommen per CDN.
