
# The Olobase Logo: Story and Usage guide

## Logo philosophy

The Olobase logo tells a single idea: **anything can be related to anything else, but within a solid structure.** The mark is a hexagonal network of six connected nodes, and each of its parts shows how Olobase thinks about data.

**A fully connected network: the essence of a knowledge graph.** Each of the six nodes is connected to the other five. In mathematics this is called a complete graph (K₆): six nodes, 15 connections. This is also the promise of Olobase: any entity can form a meaningful relationship with any other. What is drawn is not a single “subject – property – value” triple, but the network that triples form together.

**A thick frame and thin wires: structure and relationship.** The thick outer frame represents structure: schema, validation, revision history, PostgreSQL as the source of truth. The thin inner wires represent relationships: statements, links, queries. They are many, flexible and constantly changing. This is the architecture in a nutshell: a flexible graph within strict rules.

**The hexagon: nature’s most efficient structure.** Bees store honey in hexagonal cells because the hexagon gives the strongest storage with the least material. This is where the yellow’s association with honey and honeycomb comes from. A hive is also a collective store of knowledge: every bee adds a little, and everyone benefits from what has been gathered. The same is true of knowledge edited together.

**Hexagons tile.** Hexagons fit together with no gaps between them. This suggests that Olobase installations can one day be connected to each other: the idea of linked data.

**Stability.** The hexagonal ring is also the shape of the benzene ring, one of the most stable structures in chemistry. Knowledge should be the same: sourced, versioned and hard to break.

**A network’s value lies in its connections.** The value of a network grows with the number of its connections, not the number of its nodes. Six nodes on their own are six pieces of data; the 15 connections between them turn them into knowledge. The wires filling the emblem are not decoration; they are the message itself.

**One reading (optional).** The six nodes can also be matched with the six core concepts of the Olobase data model: item, property, statement, qualifier, reference and rank. This is not a design rule, but an interpretation that can be used when telling the story.

## Anatomy of the logo

The logo has two parts: the hexagonal network (the emblem) and the word “olobase” (the wordmark). Each element has a counterpart in the data model.

| Element | Appearance | Meaning |
| --- | --- | --- |
| Nodes | Six filled circles; yellow in the main logo, dark grey in v2 | Entities: the knowledge itself, what is valuable |
| Outer frame | Six thick edges | Structure: schema, validation, revision history |
| Inner wires | Nine thin lines connecting each node to its non-adjacent nodes | Relationships: statements, links, queries |
| The whole | A hexagon, pointy end up | A honeycomb: efficient and strong storage, knowledge gathered together |
| Wordmark | Lowercase “olobase” | The product name; a plain, technical and approachable voice |

Dimensions are defined within a 96-unit square: the hexagon’s circumradius is 38, the outer edge width 6.5, the inner wire width 2.4, the node radius 7.5. The mark sits to the left of the wordmark and is vertically centred on it.

## Colours

The palette is built on two colours: a dark grey that carries the structure and a yellow that marks the knowledge. The dark grey is the skeleton of the data (frame, wires, text); the yellow nodes show the entities, the points where “the light is on”. On yellow backgrounds, black is also used for the mark.

| Role | Name | HEX | RGB |
| --- | --- | --- | --- |
| Primary | Olobase dark grey | #3D3D3D | 61, 61, 61 |
| Accent | Olobase yellow | #D6A000 | 214, 160, 0 |
| Icon background (gradient, top to bottom) | Light yellow → dark yellow | #EDBD2B → #B98900 | 237, 189, 43 → 185, 137, 0 |
| Icon mark | Black | #000000 | 0, 0, 0 |
| Background | White | #FFFFFF | 255, 255, 255 |

Contrast (WCAG):

| Combination | Ratio | Use |
| --- | --- | --- |
| Dark grey on white | 10.9:1 | Suitable for text and the mark at every size |
| Yellow on white | 2.4:1 | Graphic elements only (nodes); never for text |
| Dark grey on yellow | 4.6:1 | Suitable for the app icon and yellow areas |
| Black on yellow | 8.9:1 | GitHub avatar and favicon; the clearest combination at small sizes |
| White on dark grey | 10.9:1 | Suitable for versions on dark backgrounds |

Yellow is never used as a text colour on a white background. At small sizes, the app icon (yellow gradient background, black mark) is preferred so that the yellow nodes do not get lost.

## Typography

The brand typeface is **Space Grotesk**: a geometric sans-serif by Florian Karsten, derived from Space Mono. It is free on Google Fonts and licensed for commercial use under the SIL Open Font License.

| Use | Weight | Letter spacing | Note |
| --- | --- | --- | --- |
| Wordmark (“olobase”) | 700 Bold | -0.03em | Always lowercase |
| Headings | 700 Bold | -0.02em |  |
| Labels and subheadings | 500 Medium | 0.04em |  |
| Body text | 400 Regular | 0 |  |

Once final, the wordmark is not left as live text that depends on the font; it is converted to outlines. That way the logo looks exactly the same where the font is not loaded.

## Usage rules

The logo has four official versions; choose the right one for the background and the use.

| Version | Background | Mark | Wordmark | When |
| --- | --- | --- | --- | --- |
| Main logo | White or very light | Dark grey frame and wires, yellow nodes | Dark grey | Website, documentation, presentations |
| Main logo v2 (single colour) | White or very light | Entirely dark grey | Dark grey | Formal documents, single-colour print, understated uses |
| Reversed logo | Dark grey or dark | White frame and wires, yellow nodes | White | Dark themes, dark backgrounds |
| App icon | Yellow gradient square (#EDBD2B → #B98900, corner radius about 21% of the side) | Black | None | GitHub avatar, favicon, app icon, social media |

The GitHub avatar is used as a square filled to the edges, because the platform rounds the corners itself.

**Clear space.** Leave space equal to the diameter of one node on all four sides of the logo. No other text, image or edge may enter this space.

**Small sizes.** At small sizes the inner wires blur into each other, so the icon is simplified by size:

- 64 px and above: the full emblem with all wires.
- 32–48 px: the frame, the nodes and the three long wires through the centre.
- 16 px (browser tab): the frame and the nodes only.
- Full logo (mark + wordmark): at least 120 px wide on screen, at least 30 mm in print.

**Alignment.** The mark sits to the left of the wordmark and is vertically centred on it; the space between them is about a quarter of the wordmark’s height.

**Files.** The vector files (SVG, PDF, EPS) are ready, with the text converted to outlines; they can be opened in Illustrator and saved as .ai. The favicon set consists of favicon.ico (16–256 px), favicon.svg, apple-touch-icon and 192/512 px PNGs.

| File | Contents |
| --- | --- |
| `olobase-logo-vektor/olobase-logo-yatay.*` | Main logo, horizontal (mark + wordmark) |
| `olobase-logo-vektor/olobase-logo-yatay-v2.*` | Main logo v2, single colour |
| `olobase-logo-vektor/olobase-logo-yatay-koyu-zemin-icin.*` | Reversed logo, for dark backgrounds |
| `olobase-logo-vektor/olobase-amblem.*` | Emblem only |
| `olobase-logo-vektor/olobase-amblem-v2.*` | Emblem only, single colour |
| `olobase-logo-vektor/olobase-github-altigen.*` | App icon (GitHub avatar) |
| `olobase-favicon/` | Favicon set |
| `olobase-amblem.png`, `favicon.ico` | Emblem as PNG, favicon |
| `Olobase logo concepts - Page 1.pdf` | Concept sketches |

## Don’ts

The logo is strong when it looks the same everywhere. Do not:

- Distort, stretch or rotate the mark (the pointy end of the hexagon is always up)
- Add or remove nodes, wires or edges; small-size simplifications follow the rules above only
- Colour the nodes differently (they all share one colour: yellow in the main logo, dark grey in v2)
- Make the inner wires as thick as the outer frame; the difference in weight between structure and relationship is kept
- Add colours outside the palette, gradients (other than the approved yellow gradient of the app icon), shadows or 3D effects
- Write the wordmark in capitals or set it in another typeface
- Swap the mark and the wordmark, or change the space between them at will
- Place the logo on busy photographs or low-contrast backgrounds

## The story in one sentence, and short texts

The logo’s story, told at different lengths:

- **Tagline:** Everything connects. (Turkish: *Her şey her şeyle ilişkilidir.*)
- **Short description (social media, GitHub):** The Olobase logo draws a knowledge graph: six connected nodes within a solid hexagon.
- **Long description (About page):** Each of the six nodes in the Olobase logo is connected to the other five: every entity can relate to any other. The thick outer frame shows the structure that makes the data reliable; the thin inner wires show the relationships that keep growing. The hexagon, like the honeycomb where bees store their honey, is the most efficient and sturdy form of storage: a solid foundation for knowledge gathered together.
