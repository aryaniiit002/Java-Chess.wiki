Welcome to the Java-Chess wiki!

### Directory Structure of Source Code `./src`.

<pre>
./src
├── main
│   └── java
│       └── com
│           └── chess
│               ├── engine
│               │   └── classic
│               │       ├── Alliance.java
│               │       ├── board
│               │       │   ├── Board.java
│               │       │   ├── BoardUtils.java
│               │       │   ├── Move.java
│               │       │   ├── MoveTransition.java
│               │       │   └── MoveUtils.java
│               │       ├── pieces
│               │       │   ├── Bishop.java
│               │       │   ├── King.java
│               │       │   ├── Knight.java
│               │       │   ├── Pawn.java
│               │       │   ├── Piece.java
│               │       │   ├── PieceUtils.java
│               │       │   ├── Queen.java
│               │       │   └── Rook.java
│               │       └── player
│               │           ├── ai
│               │           │   ├── AlphaBetaWithMoveOrdering.java
│               │           │   ├── BoardEvaluator.java
│               │           │   ├── IterativeDeepening.java
│               │           │   ├── KingSafetyAnalyzer.java
│               │           │   ├── MiniMax.java
│               │           │   ├── MoveOrdering.java
│               │           │   ├── MoveStrategy.java
│               │           │   ├── PawnStructureAnalyzer.java
│               │           │   ├── RookStructureAnalyzer.java
│               │           │   ├── StandardBoardEvaluator.java
│               │           │   └── StockAlphaBeta.java
│               │           ├── BlackPlayer.java
│               │           ├── Player.java
│               │           └── WhitePlayer.java
│               ├── gui
│               │   ├── DebugPanel.java
│               │   ├── GameHistoryPanel.java
│               │   ├── GameSetup.java
│               │   ├── Table.java
│               │   └── TakenPiecesPanel.java
│               ├── JChess.java
│               └── pgn
│                   ├── FenUtilities.java
│                   ├── GameFactory.java
│                   ├── Game.java
│                   ├── InvalidGame.java
│                   ├── MySqlGamePersistence.java
│                   ├── ParsePGNException.java
│                   ├── PGNGameTags.java
│                   ├── PGNPersistence.java
│                   ├── PGNUtilities.java
│                   ├── Playable.java
│                   ├── PlayPGNException.java
│                   └── ValidGame.java
└── tests
    └── java
        └── com
            └── chess
                ├── ChessTestSuite.java
                ├── pgn
                │   ├── queenPromotion.pgn
                │   ├── smallerTest.pgn
                │   ├── t10.pgn
                │   ├── t1.pgn
                │   ├── t2.pgn
                │   ├── t3.pgn
                │   ├── t4.pgn
                │   ├── t5.pgn
                │   ├── t6.pgn
                │   ├── t7.pgn
                │   ├── t8.pgn
                │   └── t9.pgn
                ├── TestAlphaBeta.java
                ├── TestBoard.java
                ├── TestCastling.java
                ├── TestCheckmate.java
                ├── TestEngine.java
                ├── TestFENParser.java
                ├── TestIterativeDeepening.java
                ├── TestKingSafety.java
                ├── TestMiniMax.java
                ├── TestPawnStructure.java
                ├── TestPGNParser.java
                ├── TestPieces.java
                ├── TestPlayer.java
                ├── TestRookStructure.java
                └── TestStaleMate.java

17 directories, 74 files

</pre>