# Schachtrainer

Persönlicher Schachtrainer im Browser: gegen Computer-Charaktere spielen, Puzzles mit Einstufung,
Partieanalyse mit Zugbewertungen, eigene Fehler wiederholen, Eröffnungen und Endspiele üben.
Unter „Mein Profil“ lädt die App die eigenen chess.com-Partien über die öffentliche API und wertet sie
im Browser mit Stockfish aus. Alle Daten bleiben im Browser (localStorage).

- Engine: [Stockfish 19](https://stockfishchess.org) (GPL-3.0), geladen von unpkg
- Brett: [Chessground](https://github.com/lichess-org/chessground) (GPL-3.0), Züge: [chess.js](https://github.com/jhlywa/chess.js) (BSD-2)
- Figuren: Merida von Armando Hernandez Marroquin (GPL-2.0-or-later)
- Taktik-Puzzles: [Lichess-Puzzle-Datenbank](https://database.lichess.org/#puzzles) (CC0)

Lizenz: GPL-3.0-or-later.
