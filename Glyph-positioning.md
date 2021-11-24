> This page is to do with where to place the glyphs from `font.ttf`, and not to do with positioning of glyphs in a terminal window.

Glyphs should be placed in the order given in `font.ttf` with the first glyph at `0x1113`. If you cannot do this, find somewhere you can fit them all in and change the characters in the source code (`recipe.rs::Ingredient::char` trait and `grid.rs::SPACE` constant) to the right characters for you

# Which glyph is which

| Position | Glyph |
|---|---|
| 0x1113 | Input |
| 0x1114 | Output |
| 0x1115 | Power left |
| 0x1116 | Power right |
| 0x1117 | Comb1(1) |
| 0x1118 | Comb1(2) |
| 0x1119 | Comb2(1) |
| 0x111a | Comb2(2) |
| 0x111b | Split |
| 0x111c | Merge |
| 0x111d | Pipe(lr) |
| 0x111e | Pipe(lu) |
| 0x111f | Pipe(ld) |
| 0x1120 | Pipe(dr) |
| 0x1121 | Pipe(ur) |
| 0x1122 | Space |
| 0x1123 | Cold |
| 0x1124 | Pink |
| 0x1125 | Hot |
| 0x1126 | Cat |
| 0x1127 | Milk |
| 0x1128 | Water |
| 0x1129 | Coffee |
| 0x112a | Metal |
| 0x112b | Other metal |
| 0x112c | Vodka |

You may have noticed that 0x1122 is a space which may seem unnecessary. All the glyphs are a specific width and height that is not the same as a normal glyph, so a space has been added to ensure that the blank tiles have the same dimensions as the other tiles