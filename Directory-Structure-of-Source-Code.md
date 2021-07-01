Welcome to the Java-Chess wiki!

### Directory Structure of Source Code `./src/main`.

<pre>
./src/main
└── java
    └── com
        └── chess
            ├── engine
            │   └── classic
            │       ├── Alliance.java
            │       ├── board
            │       │   ├── Board.java
            │       │   ├── BoardUtils.java
            │       │   ├── Move.java
            │       │   ├── MoveTransition.java
            │       │   └── MoveUtils.java
            │       ├── pieces
            │       │   ├── Bishop.java
            │       │   ├── King.java
            │       │   ├── Knight.java
            │       │   ├── Pawn.java
            │       │   ├── Piece.java
            │       │   ├── PieceUtils.java
            │       │   ├── Queen.java
            │       │   └── Rook.java
            │       └── player
            │           ├── ai
            │           │   ├── AlphaBetaWithMoveOrdering.java
            │           │   ├── BoardEvaluator.java
            │           │   ├── IterativeDeepening.java
            │           │   ├── KingSafetyAnalyzer.java
            │           │   ├── MiniMax.java
            │           │   ├── MoveOrdering.java
            │           │   ├── MoveStrategy.java
            │           │   ├── PawnStructureAnalyzer.java
            │           │   ├── RookStructureAnalyzer.java
            │           │   ├── StandardBoardEvaluator.java
            │           │   └── StockAlphaBeta.java
            │           ├── BlackPlayer.java
            │           ├── Player.java
            │           └── WhitePlayer.java
            ├── gui
            │   ├── DebugPanel.java
            │   ├── GameHistoryPanel.java
            │   ├── GameSetup.java
            │   ├── Table.java
            │   └── TakenPiecesPanel.java
            ├── JChess.java
            └── pgn
                ├── FenUtilities.java
                ├── GameFactory.java
                ├── Game.java
                ├── InvalidGame.java
                ├── MySqlGamePersistence.java
                ├── ParsePGNException.java
                ├── PGNGameTags.java
                ├── PGNPersistence.java
                ├── PGNUtilities.java
                ├── Playable.java
                ├── PlayPGNException.java
                └── ValidGame.java

11 directories, 46 files

</pre>