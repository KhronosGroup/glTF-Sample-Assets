## Screenshot

![screenshot](screenshot/screenshot_Large.jpg)<br/>
_Screenshot of the MiniChess model._

## Description

A complete chess game with a built-in computer opponent, running entirely inside the glTF file, using [`KHR_interactivity`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_interactivity). No scripting or application code is needed. It has two play modes:

- **Human vs Computer**: Click one of your pieces (White), then click the target square. The computer answers with Black.
- **Computer vs Computer**: Click the play button on the front rail and the computer plays both sides automatically. Click it again (pause) to stop and take over.

The reset button (circular arrow) starts a new game. The glowing halo around a king shows whose turn it is. Pieces lift on hover, move along an arc, and captured pieces are placed beside the board. Castling and pawn promotion are supported.

The chess engine is [Toledo Javascript Chess](https://nanochess.org/chess4.html) by Oscar Toledo G. Its JavaScript source was compiled into `KHR_interactivity` graphs. The move search is spread over several frames (a fixed step budget per tick), so the scene keeps rendering while the computer is thinking.

The graph also sends custom events, which an app can listen to: `mini-chess:move`, `mini-chess:turn` and `mini-chess:reset-complete`. An app can control the game by sending `mini-chess:reset`, `mini-chess:self-play` and `mini-chess:click` to the graph.

This is a large graph (about 8,700 interactivity nodes), so it is also a good performance test for viewers.

## Extensions

* [`KHR_interactivity`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_interactivity) contains the game and the chess engine.
* [`KHR_node_selectability`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_node_selectability) marks the squares, pieces and buttons that can be clicked.
* [`KHR_node_hoverability`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_node_hoverability) lets the graph react when the pointer enters or leaves a piece or square.
* [`KHR_node_visibility`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_node_visibility) shows and hides parts of the scene, such as highlights.
* [`KHR_materials_unlit`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_materials_unlit) and [`KHR_materials_clearcoat`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_materials_clearcoat) are used for materials such as the king's halo and the lacquered board frame.

## Authoring

This model was created with a JavaScript generator that builds the scene and compiles the chess engine into `KHR_interactivity` graphs.

## Credits

Donated by Needle Tools GmbH for glTF testing. The Needle logo on the name plate is a trademark of Needle Tools GmbH.

Chess engine: Toledo Javascript Chess, Copyright (c) 2009 Oscar Toledo G., [nanochess.org](https://nanochess.org/). Based on the indented fork [azer/toledo-chess](https://github.com/azer/toledo-chess).
