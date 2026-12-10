# tree2go options reference guide

Every tree2go option, grouped as in the app: the left panel section by section, the header menus, the `Right-click` menus and the canvas. The **Appears when** column says what an option needs before it shows up.

Until a tree is open, every section but Tree and Attachments is grayed out.

## Contents

**Left panel**

- [Tree](#tree)
- [Layout](#layout)
- [Tree cloud](#tree-cloud)
- [Branches](#branches)
- [Branch values](#branch-values)
- [Nodes](#nodes)
- [Node values](#node-values)
- [Tip labels](#tip-labels)
- [Clades](#clades)
- [Fossils](#fossils)
- [Phylogenetic networks](#phylogenetic-networks)
- [Scale bar](#scale-bar)
- [Time axis](#time-axis)
- [Ancestral reconstructions](#ancestral-reconstructions)
- [Attachments](#attachments)
- [Side plots](#side-plots)
- [Legends](#legends)
- [Split into pages](#split-into-pages)
- [Geography](#geography)
- [Images and visual elements](#images-and-visual-elements)
- [Tanglegram](#tanglegram)

**Header menus**

- [Import and Save](#import-and-save)
- [Page settings](#page-settings)
- [Export](#export)

**Right-click and canvas**

- [Right-click menus](#right-click-menus)
- [On the canvas](#on-the-canvas)



<details open class="refgroup">
<summary><strong style="font-size:1.5em">Left panel</strong></summary>

> The left panel sets the look of the whole tree at once: a change there applies to every element of that kind.

## Tree

Load or paste a tree, in Newick or NEXUS. A file with many trees (for example a BEAST or MrBayes posterior) opens as a tree set, which can be summarized into one tree.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Burn-in` | Share of the first trees of the chain left out of every summary (of each run, with several runs). Applying it rebuilds the summary tree, so the tree and its age densities use the same trees. | 0 to 99% | 0% | A file with several trees is open |
| `Runs used`¹ | The runs used by the summary trees, support values, age densities and ASDSF. The ASDSF of the runs used is given under it. | all<br>Run numbers (1,2,4)<br>A range (1-3) | all | The trees come from several runs |
| `Trees in time` | Whether the trees are dated (with a clock, including trees dated by their tips). Recognized automatically from the files. In dated trees, leaving it off misplaces everything that depends on node ages, such as summary ages and age densities. | On<br>Off | Recognized from the trees | A file with several trees is open, with branch lengths and rooted |
| `Show tree number` | Shows one sampled tree of the file, by its position. | Number | 1 | A file with several trees is open |
| `Summary tree` | How the trees of the file are summarized into one. | Majority rule²<br>Strict consensus³<br>Maximum compatible⁴<br>Maximum clade credibility (MCC)⁵<br>Maximum a posteriori (MAP)⁶ | Majority rule | A file with several trees is open, **MAP** needs the posterior of each tree in the file (as a `.p` or `.log` file in Attachments, one for each run used when the trees come from several runs) |
| `Clades in more than` | Clades must be found in more than this share of the trees to be kept. | 50 to 100% | 50% | `Summary tree` is **Majority rule** |
| `Node ages` | How the summary tree gets its node ages from all the trees. The median matches the center of the age densities drawn on the nodes. | Median<br>Mean | Median | `Summary tree` is not **MAP**, and the trees are dated and rooted |
| `Build summary tree` | Builds and shows the chosen summary tree. |  |  | A file with several trees is open |

¹ ASDSF (average standard deviation of split frequencies), as MrBayes reports it: for every split found in at least 10% of the trees of some run, the standard deviation of its frequency across the runs used, averaged over those splits. It needs at least two runs. MrBayes takes values below 0.01 as a sign that the runs converged on the same trees.  
² Majority rule: keeps every clade found in more than the chosen share of the trees (more than half by default), and gives each one that share as its support.  
³ Strict consensus: keeps only the clades found in every tree. Where the trees disagree, the branches join in a polytomy.  
⁴ Maximum compatible: the majority-rule tree plus the less frequent clades that do not conflict with it, added from the most to the least frequent (allcompat in MrBayes).  
⁵ MCC (maximum clade credibility): the sampled tree whose clades have the highest product of their frequencies, as in TreeAnnotator. Each node gets the median or mean age of its clade in all the trees.  
⁶ MAP (maximum a posteriori): the sampled tree with the highest posterior probability, read from the trees file (BEAST) or from the attached log (`.log` of BEAST2, `.p` of MrBayes). With several runs, attach the `.p` file of each run (they can be chosen together): each is matched with its run by the file name (`analysis.run2.p` with `analysis.run2.t`) or by the run number in it, and tree2go asks which run a file belongs to when its name does not say.  

> **Large files.** For files with more than 10,000 trees, or larger than 150 MB, a window sets the burn-in and how many trees to keep (evenly spaced or at random with a seed), so only those are read. 10,000 trees are more than enough for summary trees. The Tree set part then shows how the trees were resampled, so another burn-in is not applied by mistake. MrBayes clock trees are divided by the clock rate in each tree's header, so summary ages are in time units, as in MrBayes. The last tree set is kept in the browser and comes back with its burn-in and summary.

> **Several runs.** Several files of trees, such as the `.t` files of the runs of a MrBayes analysis, can be opened together as one set. The runs are numbered in the order of their file names and must hold the same tips. The burn-in applies to each run, and the same number of trees is kept from each. Each tree remembers its run, so summary trees and the ASDSF can use only some runs (`Runs used`), and the MAP tree reads the `.p` file of each run.

> **Damaged annotations.** If another program has broken a file's annotations, tree2go shows where and offers to repair them when loading it. Values that were removed from the file cannot be recovered. A missing closing brace is put back where it was. A missing opening brace cannot be placed for sure, so the file is loaded as it is.

> **Summary trees.** In unrooted trees, the branch lengths of the majority-rule, strict and maximum compatible trees are the mean length of each branch over the trees that contain it, as in MrBayes. Every summary tree is annotated as TreeAnnotator does: each node gets its `posterior`, and the mean, median, 95% HPD and range of its height (in time trees), its branch length and every numeric annotation of the trees, such as `rate`, `rate_median`, `rate_95%_HPD` and `rate_range`.

> **Test performance.** Times tree2go on this computer with a tree of 20,000 tips and sets of 1,000 and 10,000 trees (about 38 MB to download), and shows each result next to the time on the computer tree2go was tuned on. It appears when the app is opened with `?bench=manual` at the end of its address. Your work is kept.

### › Reading properties

For files with several trees: how tree2go keeps its copy of each tree, used to show another tree, pick the MCC or MAP tree, draw the tree cloud and export the set. Supports, ages and summary trees are always computed at full precision.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Significant digits of branch lengths`¹ | Precision of the branch lengths in the copy kept of each tree. | 1 to 10 | 6 |  |
| `Keep the trees in a compact binary form`² | Keeps each tree as numbers (topology, branch lengths, tip numbers and supports) instead of text, which takes about half the memory. | On<br>Off | On |  |

¹ Fewer than 6 digits can round short branches, or make them zero, while more digits keep more precision but take more memory and time with many trees.  
² Without it each tree is kept as text, as in earlier versions. Networks are always kept as text.  

## Layout

The shape of the tree and its overall size.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Shape`¹ | Overall form of the tree. | Rectangular<br>Circular<br>Fan<br>Unrooted | Rectangular |  |
| `Orientation` | Horizontal (tips on the right), vertical (tips on top) or turned by any angle. The time axis, the scale bar and the clade names turn with the tree. Split into pages works on horizontal trees only. | Horizontal<br>Vertical<br>Custom | Horizontal | `Shape` is **Rectangular** |
| `Angle` | Turns the tree clockwise, where 0° is horizontal and 270° is vertical with the tips on top. At other angles the text turns with the tree, and pages and alignment guides are off, as on circular trees. | 0 to 359° | 0° | `Shape` is **Rectangular**, `Orientation` is **Custom** |
| `Scale bar on a vertical tree` | Turns with the tree, vertical like the branches, or stays horizontal under the root. | Turns with the tree<br>Horizontal | Turns with the tree | `Shape` is **Rectangular**, `Orientation` is **Vertical**, `Show scale bar` is **On**, `Show time axis (dated trees)` is **Off** |
| `Text on a vertical tree` | Vertical: every text reads from bottom to top. Horizontal: tip names read at 45 degrees and values across their branch. The texts of the side plots always stay upright. | Vertical<br>Horizontal | Vertical | `Shape` is **Rectangular**, `Orientation` is **Vertical** |
| `Use branch lengths` | Draws branches proportional to their lengths, when **Off** the tree is a cladogram. | On<br>Off | On |  |
| `Order nodes`² | Sorts every node by clade size, once, for the whole tree. | Increasing<br>Decreasing |  |  |
| `Rename tips from a file…` | Renames tips from a two-column file, with the current name first and the new one second. A renamed tip keeps its original name underneath, so it stays linked to its data. When exporting as Newick or NEXUS, tree2go asks whether to write the new names or the original ones. | File |  |  |
| `Width` | Horizontal size of the tree, without labels. | 80 to 4000 px | 700 px | **Rectangular** layout |
| `Height` | Vertical distance between neighboring tips. | 3 to 80 px | 18 px | **Rectangular** layout |
| `Radius` |  | 40 to 3000 px | 320 px | **Circular**, **Fan** or **Unrooted** layout |
| `Inner radius (center gap)` | Empty circle left at the center. With the tree turned inside out, it widens the empty circle in the middle, moving everything outwards, for example to place an image there. | 0 to 1500 px | 0 px | `Shape` is **Circular** or **Fan** |
| `Total angle` | How much of the circle the tree fills. | 20 to 360° | 360° | `Shape` is **Circular** |
| `Fan opening` | Angle covered by a fan tree. | 20 to 359° | 180° | `Shape` is **Fan** |
| `Rotation` | Turns the whole circular, fan or unrooted tree. | −180 to 180° | 0° | **Circular**, **Fan** or **Unrooted** layout |
| `Root branch` | Short branch drawn before the root, which can hold its values. | 0 to 80 px | 0 px | `Shape` is not **Unrooted** |

¹ Locked while the page has images (maps do not count).<br>
² Affects the whole tree.

## Tree cloud

Draws the trees of a dated posterior sample (after the burn-in) faintly behind the current tree, dense where the trees agree and spread out where they differ. It needs a rectangular tree and a file with several dated trees.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Show the trees of the sample` | Draws the cloud of trees with the tree shown. |  On<br>Off | Off | A dated tree set is loaded |
| `Trees drawn` | As a number of trees or as a percentage of the sample. Drawing more trees can slow the view down considerably, since every tree adds lines for the browser to draw. | A number<br>A percentage | A number | `Show the trees of the sample` is **On** |
| `Number of trees` |  | 1 to 100000 | 300 | `Show the trees of the sample` is **On**, `Trees drawn` is **A number** |
| `Percentage of the trees` |  | 1 to 100% | 10% | `Show the trees of the sample` is **On**, `Trees drawn` is **A percentage** |
| `Which trees` | Evenly spaced along the sample, or a random sample that the seed makes repeatable. | Evenly spaced<br>At random | Evenly spaced | `Show the trees of the sample` is **On** |
| `Seed` | The same seed always draws the same trees. | 0 to 999999 | 123 | `Show the trees of the sample` is **On**, `Which trees` is **At random** |
| `Color` |  | Color | <img src="img/colors/2F5D8C.svg" alt="#2F5D8C" align="absmiddle"> #2F5D8C | `Show the trees of the sample` is **On** |
| `Opacity of each tree` | Where many trees overlap, the cloud gets darker. | 1 to 100% | 6% | `Show the trees of the sample` is **On** |
| `Line width` |  | 0.1 to 10 px | 0.8 px | `Show the trees of the sample` is **On** |
| `Place` |  | Behind the tree<br>In front | Behind the tree | `Show the trees of the sample` is **On** |

## Branches

Width, color and line style of every branch (a value given to a branch from its `Right-click` menu always wins over the general panel).

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Line width` |  | 1 to 20 px | 1 px |  |
| `Branch color` |  | Color | <img src="img/colors/1F1F1F.svg" alt="#1F1F1F" align="absmiddle"> #1F1F1F |  |
| `Line ends` | Shape of the ends of every line. | Round<br>Square | Round |  |
| `Branch angle` | Angle at which branches leave their node. At 90° you get the classic square tree, and lower values slant them. | 45 to 90° | 90° | **Rectangular** layout |
| `Rounded corners` | Rounds the bend where a branch turns toward its child. | 0 to 30 px | 0 px | **Rectangular** layout |
| `Line style` |  | Solid<br>Dashed<br>Dotted | Solid |  |
| `Dash length (also fossils)` | Used by dashed branches and by grafted fossils. | 1 to 30 px | 5 px |  |
| `Gap between dashes or dots` |  | 1 to 30 px | 3 px |  |

### › Color by data

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Value`¹ | The tree annotation or table column that sets the colors. They all come in one list, with the branch length (raw) first, then every tree annotation and every table column (with the table name). | List | None |  |
| `Palette` | The scale colors, either your own or a standard palette such as Viridis or Inferno. Those marked ✓ stay distinguishable with the common forms of color blindness. | Custom colors<br>tree2go<br>Okabe-Ito ✓<br>Paul Tol bright ✓<br>Viridis ✓<br>Inferno ✓<br>Magma ✓<br>Plasma ✓<br>Cividis ✓<br>Turbo<br>Spectral<br>Blue to red ✓ | Custom colors | `Value` is set |
| `Reverse the colors` | Runs the palette the other way, low values taking the colors of the high ones. | On<br>Off | Off | `Value` is set |
| `Hue shift` | Turns the hue of every color of the palette. | −180 to 180° | 0° | `Value` is set |
| `Low values` |  | Color | <img src="img/colors/2C7BB6.svg" alt="#2C7BB6" align="absmiddle"> #2C7BB6 | `Value` is set, `Palette` is **Custom colors** |
| `Use a middle color` | Adds a third color for values in the middle of the range. | On<br>Off | On | `Value` is set, `Palette` is **Custom colors** |
| `Middle values` |  | Color | <img src="img/colors/FFFFBF.svg" alt="#FFFFBF" align="absmiddle"> #FFFFBF | `Value` is set, `Use a middle color` is **On**, `Palette` is **Custom colors** |
| `High values` |  | Color | <img src="img/colors/D7191C.svg" alt="#D7191C" align="absmiddle"> #D7191C | `Value` is set, `Palette` is **Custom colors** |
| `Logarithmic scale (log₁₀)` | Uses the base-10 logarithm of the values for the colors. The legend also shows the value in the middle of the scale. | On<br>Off | Off | `Value` is set |
| `Lowest value of the scale` | Fixes the start of the scale, empty uses the lowest value found. | −10¹² to 10¹² |  | `Value` is set |
| `Highest value of the scale` | Fixes the end of the scale, empty uses the highest value found. | −10¹² to 10¹² |  | `Value` is set |
| `Show a color legend` |  | On<br>Off | On | `Value` is set |

¹ Color the branches by a value read from the tree, such as a rate or a posterior annotation, or from a table in Attachments with tips and internal nodes named as in the tree.  

### › Width by data

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Value`¹ | The tree annotation or table column that sets the widths. They all come in one list, with the branch length (raw) first, then every tree annotation and every table column (with the table name). | List | None |  |
| `Thinnest` | Width of the branch with the lowest value. | 0.1 to 10 px | 0.5 px | `Value` is set |
| `Thickest` | Width of the branch with the highest value. | 0.5 to 20 px | 5 px | `Value` is set |
| `Logarithmic scale (log₁₀)` | Uses the base-10 logarithm of the values for the widths, so each tenfold step gets the same share. The legend shows the values themselves. | On<br>Off | Off | `Value` is set |
| `Show legend` |  | On<br>Off | On | `Value` is set |

¹ Make the branches thicker where a value is higher, for example a rate or a posterior probability, read from the tree or from an attached table.  

## Branch values

Labels with the length or annotations for each branch.

### › Values on the branches

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Show a value on each branch` | Writes a number on every branch. | On<br>Off | Off |  |
| `Value` | One list with the branch length (raw) first, then every tree annotation and every table column (with the table name). | List | Branch length | `Show a value on each branch` is **On** |
| `Decimals` |  | 0, 1, 2, 3, 4, 5, 6 | 3 | `Show a value on each branch` is **On** |
| `Text size` |  | 1 to 100 px | 8 px | `Show a value on each branch` is **On** |
| `Color of the values` | One color for all, the color of each branch (its color by data, a clade color or the line color), or a color from a parameter of its own, whatever the color of the branches. | One color<br>Like their branch<br>By data | One color | `Show a value on each branch` is **On** |
| `Colored by` | The parameter that gives the colors, such as branch length (raw), a tree annotation or a table column. | List | Branch length (raw) | `Show a value on each branch` is **On**, `Color of the values` is **By data** |
| `Palette` | Scale colors. Those marked ✓ stay distinguishable with the common forms of color blindness. | Custom colors<br>tree2go<br>Okabe-Ito ✓<br>Paul Tol bright ✓<br>Viridis ✓<br>Inferno ✓<br>Magma ✓<br>Plasma ✓<br>Cividis ✓<br>Turbo<br>Spectral<br>Blue to red ✓ | Viridis | `Show a value on each branch` is **On**, `Color of the values` is **By data** |
| `Low values` |  | Color | <img src="img/colors/2C7BB6.svg" alt="#2C7BB6" align="absmiddle"> #2C7BB6 | `Show a value on each branch` is **On**, `Color of the values` is **By data**, `Palette` is **Custom colors** |
| `Use a middle color` | Adds a third color for values in the middle of the range. | On<br>Off | On | `Show a value on each branch` is **On**, `Color of the values` is **By data**, `Palette` is **Custom colors** |
| `Middle values` |  | Color | <img src="img/colors/FFFFBF.svg" alt="#FFFFBF" align="absmiddle"> #FFFFBF | `Show a value on each branch` is **On**, `Color of the values` is **By data**, `Palette` is **Custom colors**, `Use a middle color` is **On** |
| `High values` |  | Color | <img src="img/colors/D7191C.svg" alt="#D7191C" align="absmiddle"> #D7191C | `Show a value on each branch` is **On**, `Color of the values` is **By data**, `Palette` is **Custom colors** |
| `Reverse the colors` |  | On<br>Off | Off | `Show a value on each branch` is **On**, `Color of the values` is **By data** |
| `Show a color legend` | Adds a legend with the colors and the range of the values. | On<br>Off | On | `Show a value on each branch` is **On**, `Color of the values` is **By data** |
| `Color` |  | Color | <img src="img/colors/666666.svg" alt="#666666" align="absmiddle"> #666666 | `Show a value on each branch` is **On**, `Color of the values` is **One color** |
| `Position on branch` | Where along the branch the value is written. | Left<br>Center<br>Right | Center | `Show a value on each branch` is **On** |
| `Margin from branch end` | Distance from the end of the branch, for left and right positions. | −2000 to 2000 px | 0 px | `Show a value on each branch` is **On**, `Position on branch` is not **Center** |
| `Vertical offset` | Moves the value up (positive) or down (negative). | −500 to 500 px | 2 px | `Show a value on each branch` is **On** |

## Nodes

Dots on tips and internal nodes.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Dots on tips` |  | On<br>Off | Off |  |
| `Tip dot shape` | Shape of the dots on the tips. Any dot can take its own shape from its `Right-click` menu. | Circle<br>Square<br>Triangle<br>Diamond<br>Star | Circle | `Dots on tips` is **On** |
| `Tip dot size` |  | 0.5 to 12 px | 3 px | `Dots on tips` is **On** |
| `Dots on internal nodes` |  | On<br>Off | Off |  |
| `Node dot shape` | Shape of the dots on the internal nodes. | Circle<br>Square<br>Triangle<br>Diamond<br>Star | Circle | `Dots on internal nodes` is **On** |
| `Node dot size` |  | 0.5 to 12 px | 3 px | `Dots on internal nodes` is **On** |
| `Dot opacity` |  | 5 to 100% | 100% | `Dots on tips` is **On**, `Dots on internal nodes` is **On** |
| `Fill dots` |  | On<br>Off | On | `Dots on tips` is **On**, `Dots on internal nodes` is **On** |
| `Dot color` |  | Color | <img src="img/colors/1F1F1F.svg" alt="#1F1F1F" align="absmiddle"> #1F1F1F | `Dots on tips` is **On**, `Dots on internal nodes` is **On**, `Fill dots` is **On** |
| `Dot border` |  | Solid<br>Dashed<br>Dotted<br>None | None | `Dots on tips` is **On**, `Dots on internal nodes` is **On** |
| `Border color` |  | Color | <img src="img/colors/1F1F1F.svg" alt="#1F1F1F" align="absmiddle"> #1F1F1F | `Dots on tips` is **On**, `Dots on internal nodes` is **On**, `Dot border` is not **None** |
| `Border width` |  | 0.05 to 50 px | 1 px | `Dots on tips` is **On**, `Dots on internal nodes` is **On**, `Dot border` is not **None** |
| `Number of dashes or dots` | How many dashes or dots go around the dot. | 1 to 60 | 12 | `Dots on tips` is **On**, `Dots on internal nodes` is **On**, `Dot border` is **Dashed** or **Dotted** |

### › Dots by data

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Value`¹ | The tree annotation or table column that sets the dots. They all come in one list, with the branch length (raw) first, then every tree annotation and every table column (with the table name). | List | None |  |
| `Palette` | The scale colors, either your own or a standard palette such as Viridis or Inferno. Those marked ✓ stay distinguishable with the common forms of color blindness. | Custom colors<br>tree2go<br>Okabe-Ito ✓<br>Paul Tol bright ✓<br>Viridis ✓<br>Inferno ✓<br>Magma ✓<br>Plasma ✓<br>Cividis ✓<br>Turbo<br>Spectral<br>Blue to red ✓ | Custom colors | `Value` is set, `Color by the value` is **On** |
| `Reverse the colors` | Runs the palette the other way, low values taking the colors of the high ones. | On<br>Off | Off | `Value` is set, `Color by the value` is **On** |
| `Hue shift` | Turns the hue of every color of the palette. | −180 to 180° | 0° | `Value` is set, `Color by the value` is **On** |
| `Color by the value` | Colors each dot along a scale from its value. | On<br>Off | On | `Value` is set |
| `Low values` |  | Color | <img src="img/colors/2C7BB6.svg" alt="#2C7BB6" align="absmiddle"> #2C7BB6 | `Value` is set, `Color by the value` is **On**, `Palette` is **Custom colors** |
| `High values` |  | Color | <img src="img/colors/D7191C.svg" alt="#D7191C" align="absmiddle"> #D7191C | `Value` is set, `Color by the value` is **On**, `Palette` is **Custom colors** |
| `Size by the value` | Makes each dot bigger as its value grows. | On<br>Off | Off | `Value` is set |
| `Smallest` | Size of the dot with the lowest value. | 0.5 to 10 px | 2 px | `Value` is set, `Size by the value` is **On** |
| `Largest` | Size of the dot with the highest value. | 1 to 20 px | 7 px | `Value` is set, `Size by the value` is **On** |
| `Show legend` |  | On<br>Off | On | `Value` is set |

¹ Give the dots a color or a size from a value, for example the posterior or a rate read from the tree, or a column of a table (nodes with a value always get a dot).  

## Node values

Support values, other values read from the tree (such as ages or probabilities), and bars on the nodes (HPD intervals or age densities from a tree set).

### › Support values

> From the tree, a support can be a node name or an annotation (`posterior`, `bootstrap`…). A node name can hold the supports of several analyses, as consensus trees write them: `98/0.95`, split by `/`, `|` or `\`, with `-` or `?` for a clade that one analysis did not find. The first part is the support, and the second can be shown with *Other node labels* > `Second value`.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Show as` | How support values are shown on the nodes. | Hidden<br>Number<br>Circles | Hidden |  |
| `Values from`¹ | Where support values come from. | Input tree<br>SIMMAP<br>Trees file | Input tree | `Show as` is not **Hidden** |
| `Decimals` | Decimals of the numbers written, or as they are written in the file. | As written<br>0, 1, 2, 3 | As written | `Show as` is **Number** |
| `Size` |  | 1 to 100 px | 9 px | `Show as` is **Number** or **Circles**, `Which values` is **Above a threshold** |
| `Color of the values` | One color for all, or the color of the branch leading to each node, or a color from a parameter of its own, whatever the color of the branches. | One color<br>Like their branch<br>By data | One color | `Show as` is not **Hidden**, `Which values` is **Above a threshold** |
| `Colored by` | The parameter that gives the colors, such as branch length (raw), a tree annotation or a table column. | List | Branch length (raw) | `Show as` is not **Hidden**, `Which values` is **Above a threshold**, `Color of the values` is **By data** |
| `Palette` | Scale colors. Those marked ✓ stay distinguishable with the common forms of color blindness. | Custom colors<br>tree2go<br>Okabe-Ito ✓<br>Paul Tol bright ✓<br>Viridis ✓<br>Inferno ✓<br>Magma ✓<br>Plasma ✓<br>Cividis ✓<br>Turbo<br>Spectral<br>Blue to red ✓ | Viridis | `Show as` is not **Hidden**, `Which values` is **Above a threshold**, `Color of the values` is **By data** |
| `Low values` |  | Color | <img src="img/colors/2C7BB6.svg" alt="#2C7BB6" align="absmiddle"> #2C7BB6 | `Show as` is not **Hidden**, `Which values` is **Above a threshold**, `Color of the values` is **By data**, `Palette` is **Custom colors** |
| `Use a middle color` | Adds a third color for values in the middle of the range. | On<br>Off | On | `Show as` is not **Hidden**, `Which values` is **Above a threshold**, `Color of the values` is **By data**, `Palette` is **Custom colors** |
| `Middle values` |  | Color | <img src="img/colors/FFFFBF.svg" alt="#FFFFBF" align="absmiddle"> #FFFFBF | `Show as` is not **Hidden**, `Which values` is **Above a threshold**, `Color of the values` is **By data**, `Palette` is **Custom colors**, `Use a middle color` is **On** |
| `High values` |  | Color | <img src="img/colors/D7191C.svg" alt="#D7191C" align="absmiddle"> #D7191C | `Show as` is not **Hidden**, `Which values` is **Above a threshold**, `Color of the values` is **By data**, `Palette` is **Custom colors** |
| `Reverse the colors` |  | On<br>Off | Off | `Show as` is not **Hidden**, `Which values` is **Above a threshold**, `Color of the values` is **By data** |
| `Show a color legend` | Adds a legend with the colors and the range of the values. | On<br>Off | On | `Show as` is not **Hidden**, `Which values` is **Above a threshold**, `Color of the values` is **By data** |
| `Color` |  | Color | <img src="img/colors/6A6A6A.svg" alt="#6A6A6A" align="absmiddle"> #6A6A6A | `Show as` is not **Hidden**, `Which values` is **Above a threshold**, `Color of the values` is **One color** |
| `Bigger circles for higher values` | Circle size grows with the support. | On<br>Off | Off | `Show as` is **Circles**, `Which values` is **Above a threshold** |
| `Circle border`, `Border color` and `Border width` | The border of the circles shown above a threshold (with categories, each category has its own). | None<br>Solid<br>Dashed<br>Dotted, a color, 0.05 to 20 px | None, #1f1f1f, 1 px | `Show as` is **Circles**, `Which values` is **Above a threshold** |
| `Which values` | Show the values above a threshold, or style them by ranges. | Above a threshold<br>By categories | Above a threshold | `Show as` is not **Hidden** |
| `Only when support ≥` | Values below this are not shown. | 0 to 100 | 0 | `Show as` is not **Hidden**, `Which values` is **Above a threshold** |
| `Ranges` | Each range of support gets its own look. By default, higher ranges get bigger circles (3, 3.5 and 4 px): give every range the same size to change only the color. | One card per range<br>(from, to, fill, size, border) |  | `Show as` is not **Hidden**, `Which values` is **By categories** |
| `Show category legend` |  | On<br>Off | On | `Show as` is not **Hidden**, `Which values` is **By categories** |
| `Position` | Side of the node, or the middle of its branch. | Left<br>Centered on the branch<br>Right | Left | `Show as` is **Number** |
| `Distance from the node` | Space between the node and the value. | −2000 to 2000 px | 3 px | `Show as` is **Number**, `Position` is not **Centered on the branch** |
| `Vertical offset` | Moves the value up (positive) or down (negative). | −500 to 500 px | 2 px | `Show as` is **Number** |

¹ Input tree: the labels of its internal nodes. Trees file: the percentage of trees that contain the same clade, as in bootstrap or posterior support.  

### › Other node labels

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Show`¹ | Value written next to each node, such as names, annotations or tree set summaries. | List |  |  |
| `Show as` | Writes each value, or draws a circle whose color and size can follow it. | Number<br>Circles | Number | `Show` is set |
| `Color by the value` | Colors each circle along a scale from its value. | On<br>Off | On | `Show` is set, `Show as` is **Circles** |
| `Low values` |  | Color | <img src="img/colors/2C7BB6.svg" alt="#2C7BB6" align="absmiddle"> #2C7BB6 | `Show` is set, `Show as` is **Circles**, `Color by the value` is **On** |
| `High values` |  | Color | <img src="img/colors/D7191C.svg" alt="#D7191C" align="absmiddle"> #D7191C | `Show` is set, `Show as` is **Circles**, `Color by the value` is **On** |
| `Size by the value` | Makes each circle bigger as its value grows. | On<br>Off | Off | `Show` is set, `Show as` is **Circles** |
| `Circle size` |  | 0.5 to 15 px | 3.5 px | `Show` is set, `Show as` is **Circles**, `Size by the value` is **Off** |
| `Smallest` | Size of the circle with the lowest value. | 0.5 to 10 px | 2 px | `Show` is set, `Show as` is **Circles**, `Size by the value` is **On** |
| `Largest` | Size of the circle with the highest value. | 1 to 20 px | 7 px | `Show` is set, `Show as` is **Circles**, `Size by the value` is **On** |
| `Show legend` |  | On<br>Off | On | `Show` is set, `Show as` is **Circles** |
| `Decimals` |  | 0, 1, 2, 3, 4, 5, 6 | 2 | `Show` is set, `Show as` is **Number** |
| `Text size` |  | 1 to 100 px | 9 px | `Show` is set, `Stack with the support values` is not **After the support (a / b)**, `Show as` is **Number** |
| `Color of the values` | One color for all, or the color of the branch leading to each node, or a color from a parameter of its own, whatever the color of the branches. | One color<br>Like their branch<br>By data | One color | `Show` is set, `Show as` is **Number** |
| `Colored by` | The parameter that gives the colors, such as branch length (raw), a tree annotation or a table column. | List | Branch length (raw) | `Show` is set, `Show as` is **Number**, `Color of the values` is **By data** |
| `Palette` | Scale colors. Those marked ✓ stay distinguishable with the common forms of color blindness. | Custom colors<br>tree2go<br>Okabe-Ito ✓<br>Paul Tol bright ✓<br>Viridis ✓<br>Inferno ✓<br>Magma ✓<br>Plasma ✓<br>Cividis ✓<br>Turbo<br>Spectral<br>Blue to red ✓ | Viridis | `Show` is set, `Show as` is **Number**, `Color of the values` is **By data** |
| `Low values` |  | Color | <img src="img/colors/2C7BB6.svg" alt="#2C7BB6" align="absmiddle"> #2C7BB6 | `Show` is set, `Show as` is **Number**, `Color of the values` is **By data**, `Palette` is **Custom colors** |
| `Use a middle color` | Adds a third color for values in the middle of the range. | On<br>Off | On | `Show` is set, `Show as` is **Number**, `Color of the values` is **By data**, `Palette` is **Custom colors** |
| `Middle values` |  | Color | <img src="img/colors/FFFFBF.svg" alt="#FFFFBF" align="absmiddle"> #FFFFBF | `Show` is set, `Show as` is **Number**, `Color of the values` is **By data**, `Palette` is **Custom colors**, `Use a middle color` is **On** |
| `High values` |  | Color | <img src="img/colors/D7191C.svg" alt="#D7191C" align="absmiddle"> #D7191C | `Show` is set, `Show as` is **Number**, `Color of the values` is **By data**, `Palette` is **Custom colors** |
| `Reverse the colors` |  | On<br>Off | Off | `Show` is set, `Show as` is **Number**, `Color of the values` is **By data** |
| `Show a color legend` | Adds a legend with the colors and the range of the values. | On<br>Off | On | `Show` is set, `Show as` is **Number**, `Color of the values` is **By data** |
| `Color` |  | Color | <img src="img/colors/6A6A6A.svg" alt="#6A6A6A" align="absmiddle"> #6A6A6A | `Show` is set, `Stack with the support values` is not **After the support (a / b)**, `Show as` is **Number** or `Color by the value` is **Off**, `Color of the values` is **One color** |
| `Position` | Side of the node, or the middle of its branch. | Left<br>Centered on the branch<br>Right | Left | `Show` is set, `Stack with the support values` is not **After the support (a / b)**, `Show as` is **Number** |
| `Distance from the node` | Space between the node and the label. | −2000 to 2000 px | 3 px | `Show` is set, `Position` is not **Centered on the branch**, `Stack with the support values` is not **After the support (a / b)**, `Show as` is **Number** |
| `Vertical offset` | Moves the label up (positive) or down (negative). | −500 to 500 px | 2 px | `Show` is set, `Stack with the support values` is not **After the support (a / b)**, `Show as` is **Number** |
| `Stack with the support values` | Writes these labels together with the support values. | No<br>Below the branch<br>After the support (a / b) | No | `Show` is set, `Show as` is **Number** |

¹ Load a SIMMAP or a tree with annotations to write values next to the nodes. 

### › Node bars

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Draw`¹ | Uncertainty drawn on each node, either an interval from the tree or the ages from a trees file. | List |  |  |
| `Show the ages as` | Full distribution of the ages, or only its HPD interval. | Violin<br>HPD bar | Violin | `Draw` is set |
| `Height` | Thickness of the bar, or height of the violin on each side. | 1 to 40 px | 6 px | `Draw` is set |
| `Color` |  | Color | <img src="img/colors/5B8DEF.svg" alt="#5B8DEF" align="absmiddle"> #5B8DEF | `Draw` is set |
| `Opacity` |  | 5 to 100% | 45% | `Draw` is set |
| `Border` |  | Solid<br>Dashed<br>Dotted<br>None | None | `Draw` is set |
| `Border color` |  | Color | <img src="img/colors/2F5D8C.svg" alt="#2F5D8C" align="absmiddle"> #2F5D8C | `Draw` is set, `Border` is not **None** |
| `Border width` |  | 0.05 to 50 px | 0.8 px | `Draw` is set, `Border` is not **None** |
| `Mirror the density on both sides of the branch` | Draws the violin above and below the branch. | On<br>Off | On | `Draw` is set, `Show the ages as` is not **HPD bar** |
| `Smoothing` | Bandwidth of the density. Lower values keep more detail and higher values give a smoother curve. | 0.2 to 3× | 1× | `Draw` is set, `Show the ages as` is not **HPD bar** |
| `Show the HPD inside the violin` | Draws the HPD interval as a thin bar over the violin. | On<br>Off | Off | `Draw` is set, `Show the ages as` is not **HPD bar** |
| `HPD interval` | Share of the ages the interval holds. | 90%, 95%, 99% | 95% | `Draw` is set, `Show the ages as` is **HPD bar**, `Show the HPD inside the violin` is **On** |
| `HPD thickness` |  | 0.5 to 20 px | 3 px | `Draw` is set, `Show the ages as` is not **HPD bar**, `Show the HPD inside the violin` is **On** |
| `HPD color` |  | Color | <img src="img/colors/1F1F1F.svg" alt="#1F1F1F" align="absmiddle"> #1F1F1F | `Draw` is set, `Show the ages as` is not **HPD bar**, `Show the HPD inside the violin` is **On** |
| `Mark the median` | A short line at the median age. | On<br>Off | Off | `Draw` is set |
| `Median line width` |  | 0.1 to 20 px | 1.5 px | `Draw` is set, `Mark the median` is **On** |
| `Median line` |  | Solid<br>Dashed<br>Dotted | Solid | `Draw` is set, `Mark the median` is **On** |
| `Median color` |  | Color | <img src="img/colors/1F1F1F.svg" alt="#1F1F1F" align="absmiddle"> #1F1F1F | `Draw` is set, `Mark the median` is **On** |
| `Mark the mean` | A short line at the mean age, next to or instead of the median. | On<br>Off | Off | `Draw` is set |
| `Mean line width` |  | 0.1 to 20 px | 1.2 px | `Draw` is set, `Mark the mean` is **On** |
| `Mean line` |  | Solid<br>Dashed<br>Dotted | Dashed | `Draw` is set, `Mark the mean` is **On** |
| `Mean color` |  | Color | <img src="img/colors/C8553D.svg" alt="#C8553D" align="absmiddle"> #C8553D | `Draw` is set, `Mark the mean` is **On** |

¹ Ranges from the tree annotations, such as height_95%_HPD, or age densities from a file with several dated trees.  

### › Pie charts

Pie charts on the tips and on named internal nodes, read from a file: one pie per line as *Name | {A:0.3, B:0.7}*, as in SIMMAP files, or a table with the names in the first column and one column per category.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Pie charts from a file…` | Reads the file, gives each category a color of the palette and shows the pies. |  |  | A tree is loaded |
| `Show the pies` |  | On<br>Off | On | A pie file is loaded |
| `Place` | On the node, or in the middle of the branch that leads to it. | On the node<br>Middle of the branch | On the node | `Show the pies` is **On** |
| `Radius` |  | 1 to 50 px | 5 px | `Show the pies` is **On** |
| `Border width` |  | 0 to 5 px | 0.5 px | `Show the pies` is **On** |
| `Border color` |  | Color | <img src="img/colors/333333.svg" alt="#333333" align="absmiddle"> #333333 | `Show the pies` is **On**, `Border width` is above 0 |
| `Show legend` |  | On<br>Off | On | `Show the pies` is **On** |
| `Legend title` |  | Text |  | `Show the pies` is **On**, `Show legend` is **On** |
| `Category colors` | One color for each category of the file. | Color | Palette colors | A pie file is loaded |

## Tip labels

The names at the tips, with their font, size, style, color, and where they come from.

> In the texts you write, such as tip names, clade names, legend texts and labels, a part between asterisks switches italics: `Homo *sapiens*` writes *sapiens* upright when the name is in italics. Between two asterisks it switches bold: `**Homo** sapiens`, and `***both***` sets both. When a text is edited with a double click, a small bar sets the selected part in italics or bold. A backslash keeps the next character as it is: `\_` is an underscore not shown as a space, and `\*` an asterisk.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Show tip names` |  | On<br>Off | On |  |
| `Show` | What the tips show, either their names or any value from one list (branch length, age, the annotations of the tips such as height or rate, and the columns of the tables). | List | The names in the tree | `Show tip names` is **On** |
| `Keep the name, with the value after it` |  | On<br>Off | Off | `Show` is not **The names in the tree** |
| `Decimals` |  | 0 to 4 | 2 | `Show` is not **The names in the tree** |
| `Font size` |  | 1 to 200 px | 12 px |  |
| `Typeface` |  | Helvetica / Arial<br>Verdana<br>Trebuchet<br>Georgia<br>Times<br>Courier | Helvetica / Arial |  |
| `Italic` |  | On<br>Off | On |  |
| `Bold` |  | On<br>Off | Off |  |
| `Keep taxonomic qualifiers upright (cf. / aff. / gr. / sp.)` | Writes qualifiers upright inside italic names, as the codes of nomenclature ask. | On<br>Off | On | `Italic` is **On** |
| `Label color` |  | Color | <img src="img/colors/1F1F1F.svg" alt="#1F1F1F" align="absmiddle"> #1F1F1F |  |
| `Labels take their clade color`¹ | Tip names follow the color of their clade. | On<br>Off | On |  |
| `Distance from branch` |  | 0 to 60 px | 5 px |  |
| `Show underscores as spaces` | Shows *Homo_sapiens* as *Homo sapiens*. | On<br>Off | On |  |
| `Label direction on circular, fan and unrooted trees` | Easy to read flips the labels on the left half, all outward keeps them pointing away from the center. | Easy to read<br>All outward | Easy to read | **Circular**, **Fan** or **Unrooted** layout |
| `Align labels to the right` | Lines up every name in one column, with guides back to the tips. | On<br>Off | Off | `Shape` is not **Unrooted** |
| `Alignment guide` | Line from each tip to its aligned name. | Dotted<br>Solid<br>None | Dotted | `Shape` is not **Unrooted**, `Align labels to the right` is **On** |
| `Second label` › `Show` | A second label after the tip names, from the annotations of the tree or a column of a table, in upright letters. | None, an annotation or a column | None | `Show tip names` is **On** |
| `Second label` › `Separator` | Written between the name and the second label, with a space on each side. Empty, only a space. | Text | Empty | A source is chosen for the second label |

¹ Tip names use the color given to the branches of their clade.  

## Clades

Highlights behind clades, collapsed clades and clade name bars.

### › Highlights

Add a highlight from the `Right-click` menu of a branch or a clade (these options set how every highlight looks).

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Highlight opacity` |  | 0.05 to 1 | 0.55 |  |
| `Starts at`¹ | Where the colored background of a clade begins. | Root<br>Stem<br>Node<br>Crown | Node |  |
| `Ends at` | Where the colored background of a clade ends. | The tree edge<br>The clade labels | The tree edge |  |
| `Gradient` | Fades the background toward one end. | None<br>Fade out<br>Fade in | None |  |
| `Corner rounding` |  | 0 to 20 px | 0 px | **Rectangular** layout |
| `Fill the highlight` | Off leaves only its border. Each clade can also change it from its `Right-click` menu. | On<br>Off | On |  |
| `Highlight border` | A line around the highlight, drawn opaque over its fill. Each clade can also change it from its `Right-click` menu. | None<br>Solid<br>Dashed<br>Dotted | None |  |
| `Border color` and `Border width` | The color of the highlight or its own, and the width of the line. Each clade can also change them from its `Right-click` menu. | As the highlight<br>Own, a color, 0.1 to 20 px | As the highlight, 1.2 px | `Highlight border` is not **None** |
| `Border on the edge` | Where the border lies on the edge of the highlight: inside (so neighboring highlights do not overlap), centred or outside. | Inside<br>Centred<br>Outside | Centred | `Highlight border` is not **None** |
| `Highlight clades from a file…` | One group per line, as for the clade names, to highlight each group in the next color of the palette (Page settings). Each highlight can then be changed with `Right-click`, like any other. |  |  | A tree is loaded |

¹ The whole clade, from its own node.  

### › Collapsed clades

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Triangle height` | Rows a collapsed clade takes. | 1 to 10 rows | 2 rows |  |
| `Fill collapsed triangles` |  | On<br>Off | On |  |
| `Show tip count on collapsed clades` | Writes how many tips each collapsed clade holds. | On<br>Off | On |  |

### › Clade name bars

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Show the names next to the bars` | Off, only the bars are drawn. | On<br>Off | On |  |
| `Where the names go` | Next to the bar, or inside the highlight of the clade, at its top left. Clades without a highlight keep it next to the bar. A name inside can be dragged within the highlight, which grows to hold it, and its menu sets its position and padding. | Next to the bar<br>Inside the highlight | Next to the bar | `Show the names next to the bars` is **On**, **Rectangular** layout |
| `Names on circular and fan trees` | Names pointing outward, or written along the arc. | Radial<br>Curved along the arc | Radial | **Circular** or **Fan** layout, `Show the names next to the bars` is **On** |
| `Position along the arc` | Where a curved name sits along its bar. | Start<br>Center<br>End | Center | **Circular** or **Fan** layout, `Show the names next to the bars` is **On**, `Names on circular and fan trees` is **Curved along the arc** |
| `Clade bar width` |  | 1 to 12 px | 3 px |  |
| `Bar color` | One color for all the name bars, that of the branches of each clade, or that of its highlight. A color given to a bar from its `Right-click` menu comes first. | One color<br>As the branches<br>As the highlight | As the branches |  |
| `Color of the bars and names` |  | Color | <img src="img/colors/1F1F1F.svg" alt="#1F1F1F" align="absmiddle"> #1F1F1F | `Bar color` is **One color** or **As the highlight** |
| `Line up the clade bars in one column`¹ | Puts every bar at the same distance. | On<br>Off | On |  |
| `Clade bar distance from the previous element` | Space between the clade name bars and the layer before them. The layers after them move with them. | −200 to 200 px | 6 px |  |
| `Clade name distance from bar` |  | 0 to 60 px | 6 px | `Where the names go` is **Next to the bar** |
| `Clade name size` |  | 1 to 200 px | 13 px |  |
| `Clade names in bold` |  | On<br>Off | On |  |
| `Clade names in italic` |  | On<br>Off | On |  |
| `Name clades from a file…` | Adds many clade name bars at once from a file with one group per line, like *Primates={Homo sapiens, Pan troglodytes}*. One name marks that tip, two or more names their most recent common ancestor. | File |  |  |

¹ When off, each bar sits right after the labels of its own clade.  

## Fossils

Extinct tips and grafted fossils. Mark a tip as extinct, or add a fossil lineage to a branch, from its `Right-click` menu.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Tips that end before the present are extinct`¹ | In dated trees, marks tips that do not reach the present as fossils. | On<br>Off | On |  |
| `Tolerance (% of the tree height)` | Tips this close to the present still count as living. At 0, only tips at the present count as living. For very recent fossils, type a smaller value in the box (0.001%, for example). | 0 to 5% (smaller values can be typed) | 0.5% | `Tips that end before the present are extinct` is **On** |
| `Add † after the names of extinct tips and fossils` | On when some tips reach the present, and off when all the tips are fossils. Ticking or unticking it keeps that choice until another file is opened. | On<br>Off | On with living tips, off with fossils only |  |
| `Branches of extinct tips`² | Line style of extinct lineages. | Same<br>Dashed<br>Dotted | Dashed |  |

¹ In dated trees, when the youngest tip is above 0, as in a fossil-only tree, every tip is extinct (`Right-click` a tip to change it by hand).  
² Grafted fossil lineages are always drawn dashed, using the dash length and gap from Branches.  

### › Sampled ancestors

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Show tips on zero-length branches as sampled ancestors`¹ | Draws the sampled ancestors of fossilized birth-death trees as dots on their branch. Available only in trees drawn in time, where a zero-length tip is a sampled ancestor and not just a very short branch. | On<br>Off | On | The tree is drawn in time |
| `Dot size` |  | 0.5 to 10 px | 3 px | `Show tips on zero-length branches as sampled ancestors` is **On**, on a tree drawn in time |
| `Dot color` |  | Color | <img src="img/colors/1F1F1F.svg" alt="#1F1F1F" align="absmiddle"> #1F1F1F | `Show tips on zero-length branches as sampled ancestors` is **On**, on a tree drawn in time |
| `Names` | Side of the branch where their names go. | Above the branch<br>Below the branch | Above the branch | `Show tips on zero-length branches as sampled ancestors` is **On**, on a tree drawn in time |
| `Align the names with their dot` |  | Left<br>Center<br>Right | Right | `Show tips on zero-length branches as sampled ancestors` is **On**, on a tree drawn in time |
| `Distance from the branch`² | Space between the branch and the names. | −50 to 200 px | 0 px | `Show tips on zero-length branches as sampled ancestors` is **On**, on a tree drawn in time |

¹ Fossilized birth-death analyses write sampled ancestors as tips on branches of length zero. Each one is drawn as a dot on the branch of its descendants, with its name next to it.  
² `Right-click` the name of one sampled ancestor to move only that one, for example when it overlaps another name.  

## Phylogenetic networks

Networks written in extended Newick (eNewick), as PhyloNet, SNaQ or Dendroscope write them. A node with two parents appears twice with the same label: `#H` (hybridization), `#LGT` (lateral gene transfer) or `#R` (recombination). The occurrence with a subtree, like `(6)#H7`, is the hybrid node, and the bare `#H7` hangs from the donor lineage. The major edge brings most of the genome (γ above 0.5) and the minor edge the rest. Without the minor edges, what remains is the major tree. Gamma (γ) is the last field of `name:length:support:γ`. A network cannot be rerooted on or below a hybrid node. `Save Newick` writes it back in eNewick.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Show network number` | Shows one of the networks of a file by its number, such as the runs listed by SNaQ, in the order of their score. | Number | 1 | The file holds several networks |
| `Show the reticulations` | Draws each reticulation as a dashed line from the donor lineage to the hybrid node. | On<br>Off | On | A network is open |
| `Hybridization (#H)` | Color of the #H reticulations. | Color | <img src="img/colors/C8553D.svg" alt="#C8553D" align="absmiddle"> #C8553D | `Show the reticulations` is **On**, the network has #H reticulations |
| `Lateral gene transfer (#LGT)` | Color of the #LGT reticulations. | Color | <img src="img/colors/2F5D8C.svg" alt="#2F5D8C" align="absmiddle"> #2F5D8C | `Show the reticulations` is **On**, the network has #LGT reticulations |
| `Recombination (#R)` | Color of the #R reticulations. | Color | <img src="img/colors/7A4E9A.svg" alt="#7A4E9A" align="absmiddle"> #7A4E9A | `Show the reticulations` is **On**, the network has #R reticulations |
| `Width from γ` | Thicker lines for a larger share of the genome inherited through them. | On<br>Off | On | `Show the reticulations` is **On**, the network has γ values |
| `Width` |  | 0.1 to 20 px | 1.5 px | `Show the reticulations` is **On**, `Width from γ` is **Off** |
| `Thinnest (γ = 0)` | Width of a line with γ = 0. Each line takes a width between this and the thickest, in proportion to its γ. | 0.1 to 20 px | 0.6 px | `Show the reticulations` is **On**, `Width from γ` is **On** |
| `Thickest (γ = 1)` | Width of a line with γ = 1. With γ = 0.3, a line sits 30% of the way from the thinnest to the thickest. | 0.1 to 30 px | 4 px | `Show the reticulations` is **On**, `Width from γ` is **On** |
| `Dash length` |  | 0.5 to 50 px | 4 px | `Show the reticulations` is **On** |
| `Gap between dashes` |  | 0.5 to 50 px | 3 px | `Show the reticulations` is **On** |
| `Style` | Major tree: the tree of the major edges, with each minor edge drawn from the donor to the hybrid node. Full network: each hybrid node is a point of its own, where the major and the minor edge arrive as curves. | Major tree<br>Full network | Major tree | `Show the reticulations` is **On** |
| `Arrows` | Arrow heads toward the hybrid (the receiver), toward the donor, at both ends or none. | None<br>To hybrid<br>To donor<br>Both | To hybrid | `Show the reticulations` is **On** |
| `Arrow head size` | Length of each arrow head. It is always a little wider than the line. | 1 to 80 px | 8 px | `Show the reticulations` is **On**, `Arrows` is not **None** |
| `Line` |  | Straight<br>Curved | Curved | `Show the reticulations` is **On**, `Style` is **Major tree** |
| `Curvature` | How far the curve bends toward the root. | 5 to 100% | 40% | `Show the reticulations` is **On**, `Style` is **Major tree**, `Line` is **Curved** |
| `Where on the branches` | Point of each branch where the lines start and end.¹ | Centered<br>Lengths<br>Custom | Centered | `Show the reticulations` is **On** |
| `Position along the branch` | 0% is the parent end of each branch, 100% its node. | 0 to 100% | 50% | `Show the reticulations` is **On**, `Where on the branches` is **Custom** |
| `Show a value on each line` | Writes a value of each reticulation next to its line. Once selected, a value can be dragged, and its `Right-click` menu sets its size, color, offset, bold and italic. | On<br>Off | Off | `Show the reticulations` is **On**, the reticulations carry values |
| `Value` | γ, the length or the support of each reticulation, or any [&…] annotation of its two ends, as written in the file. The minor value goes on the minor edge (the reticulation line). | List | γ (inheritance) | `Show the reticulations` is **On**, `Show a value on each line` is **On** |
| `Decimals` |  | 0 to 4 | 2 | `Show the reticulations` is **On**, `Show a value on each line` is **On** |
| `Color the values like their line` | The major value takes the color of its reticulation type (#H, #LGT or #R), the minor value a lighter shade of it. | On<br>Off | On | `Show the reticulations` is **On**, `Show a value on each line` is **On** |
| `Minor value: text size` |  | 1 to 100 px | 9 px | `Show the reticulations` is **On**, `Show a value on each line` is **On** |
| `Minor value: color` |  | Color | <img src="img/colors/6A6A6A.svg" alt="#6A6A6A" align="absmiddle"> #6A6A6A | `Show the reticulations` is **On**, `Show a value on each line` is **On**, `Color the values like their line` is **Off** |
| `Minor value: horizontal offset` | Moves the minor value sideways. | −500 to 500 px | 4 px | `Show the reticulations` is **On**, `Show a value on each line` is **On** |
| `Minor value: vertical offset` | Moves the minor value up (positive) or down (negative). | −500 to 500 px | 3 px | `Show the reticulations` is **On**, `Show a value on each line` is **On** |
| `Also show the γ of the major edge` | Writes the γ of the main parent too: under the hybrid node's branch, or just before the hybrid node in a full network. | On<br>Off | Off | `Show the reticulations` is **On**, `Show a value on each line` is **On**, `Value` is **γ (inheritance)** |
| `Major value: text size` |  | 1 to 100 px | 9 px | `Show the reticulations` is **On**, `Show a value on each line` is **On**, `Also show the γ of the major edge` is **On** |
| `Major value: color` |  | Color | <img src="img/colors/6A6A6A.svg" alt="#6A6A6A" align="absmiddle"> #6A6A6A | `Show the reticulations` is **On**, `Show a value on each line` is **On**, `Also show the γ of the major edge` is **On**, `Color the values like their line` is **Off** |
| `Major value: horizontal offset` | Moves the major value sideways. | −500 to 500 px | 0 px | `Show the reticulations` is **On**, `Show a value on each line` is **On**, `Also show the γ of the major edge` is **On** |
| `Major value: vertical offset` | Moves the major value up (positive) or down (negative). | −500 to 500 px | 0 px | `Show the reticulations` is **On**, `Show a value on each line` is **On**, `Also show the γ of the major edge` is **On** |

¹ Centered: the middle of each branch. Lengths: where the network places each end, from the branch lengths of the file (without lengths, the middle). Custom: the point chosen with `Position along the branch`.  

## Scale bar

The bar that gives the scale of the branch lengths, for trees without a time axis.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Show scale bar`¹ | A bar showing a length in branch units. | On<br>Off | On |  |
| `Length` | Automatic picks a round length, custom uses your own. | Automatic<br>Custom | Automatic | `Show scale bar` is **On** |
| `Bar length` |  | 10⁻⁹ to 10⁹ | 0.1 | `Show scale bar` is **On**, `Length` is **Custom** |
| `Unit` | Written after the number and centered with it on the bar, for example Ma, subs./site or any text. | Text |  | `Show scale bar` is **On** |
| `Decimals` |  | Auto, 0, 1, 2, 3, 4 | Automatic | `Show scale bar` is **On** |
| `Vertical position` |  | Top<br>Bottom | Bottom | `Show scale bar` is **On**, the bar is locked on the canvas |
| `Horizontal position` |  | Left<br>Center<br>Right | Left | `Show scale bar` is **On**, the bar is locked on the canvas |
| `Move sideways` |  | −400 to 400 px | 0 px | `Show scale bar` is **On**, the bar is locked on the canvas |
| `Move up or down` |  | −400 to 400 px | 0 px | `Show scale bar` is **On**, the bar is locked on the canvas |
| `Line width` |  | 0.1 to 20 px | 1.2 px | `Show scale bar` is **On** |
| `End tick height` | Height of the small marks at both ends. | 0 to 20 px | 4 px | `Show scale bar` is **On** |
| `Text size` |  | 1 to 100 px | 10 px | `Show scale bar` is **On** |
| `Text distance from bar` |  | −40 to 40 px | 4 px | `Show scale bar` is **On** |
| `Color` |  | Color | <img src="img/colors/333333.svg" alt="#333333" align="absmiddle"> #333333 | `Show scale bar` is **On** |

¹ Measured in branch length units.  

## Time axis

An axis of ages for dated trees, with the geologic time scale, guide lines and shaded intervals.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Show time axis (dated trees)`¹ | Adds an axis of ages under the tree. | On<br>Off | Off | `Use branch lengths` turned **On** |
| `Position` | Below or above the tree, with its ticks and ages outward. On vertical trees, Bottom is on the right and Top on the left. With the geologic time scale, the axis goes with its boxes instead. | Bottom<br>Top | Bottom | `Show time axis (dated trees)` is **On**, rectangular trees, no geologic time scale |

¹ Needs branch lengths in time units.  

### › Ages

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Age of the youngest tip`¹ | Age where the axis starts. Ages written in labels (node ages, tree set ages, tip ages) count from it too, with the axis shown or not. When it is older than 0, all the tips are extinct. Deleting the youngest tips of a dated tree raises it, so the axis and the ages stay true. A new summary tree, a tree of the set or a new file brings it back to the age given here. | −10⁶ to 10⁶ | 0 | `Show time axis (dated trees)` is **On** |
| `Time units per branch length unit`² | Factor that turns branch lengths into ages. | 10⁻⁹ to 10⁹ | 1 | `Show time axis (dated trees)` is **On** |
| `Oldest age of the axis` | Stretches the axis and the geologic time scale past the root to an older age, for example to cover the age density of the root. | Age, in the units of the axis | Auto | `Show time axis (dated trees)` is **On**, **Rectangular** layout |
| `Axis title` |  | Text | Ma | `Show time axis (dated trees)` is **On** |
| `Show units next to the youngest value` | Writes the units after the first number of the axis. | On<br>Off | Off | `Show time axis (dated trees)` is **On** |
| `Units` |  | Text | Ma | `Show time axis (dated trees)` is **On**, `Show units next to the youngest value` is **On** |

¹ Change it when the youngest tip is not from the present, as in a fossil-only tree. All tips then count as extinct.  
² Multiplies the branch lengths to get ages. Leave it at 1 when the lengths are already in the units of the axis.  

### › Ticks

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Place ticks` | How the ages on the axis are chosen. | Automatic<br>Every…<br>Geologic<br>Custom | Automatic | `Show time axis (dated trees)` is **On** |
| `Ages` | Your own list of ages to mark, separated by commas. To show a name instead of the number, add it after an equals sign, for example 66=K–Pg. | Text |  | `Place ticks` is **Custom**, `Show time axis (dated trees)` is **On** |
| `Interval` | Distance between ticks, in the units of the axis. | 10⁻⁹ to 10⁹ | 10 | `Show time axis (dated trees)` is **On**, `Place ticks` is **Every…** |
| `Boundaries of` | Geologic units whose boundaries become ticks. | Era<br>Period<br>Epoch<br>Age | Period | `Show time axis (dated trees)` is **On**, `Place ticks` is **Geologic** |
| `Minor ticks between labels` | Small unlabeled ticks between the numbered ones. | 0 to 9 | 1 | `Show time axis (dated trees)` is **On**, `Place ticks` is not **Custom** |
| `Decimals` |  | Auto, 0, 1, 2, 3 | Automatic | `Show time axis (dated trees)` is **On** |

### › Axis look

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Line width` |  | 1 to 6 px | 1 px | `Show time axis (dated trees)` is **On** |
| `Tick length` |  | 0 to 20 px | 5 px | `Show time axis (dated trees)` is **On** |
| `Show the ages on the circles` | Writes the ages on the rings of circular trees. | On<br>Off | On | **Circular**, **Fan** or **Unrooted** layout, `Show time axis (dated trees)` is **On** |
| `Number size` |  | 1 to 100 px | 10 px | **Rectangular** layout, **Circular** or **Fan** layout, `Show time axis (dated trees)` is **On**, `Show the ages on the circles` is **On** |
| `Space between numbers and axis` |  | 0 to 30 px | 3 px | `Show time axis (dated trees)` is **On** |
| `Title size` |  | 1 to 100 px | 11 px | `Show time axis (dated trees)` is **On** |
| `Distance from the tree` | Space between the tree and the axis. | 0 to 60 px | 8 px | `Show time axis (dated trees)` is **On** |
| `Axis color` |  | Color | <img src="img/colors/333333.svg" alt="#333333" align="absmiddle"> #333333 | `Show time axis (dated trees)` is **On** |
| `Guide lines at each label` | Lines across the tree at every labeled age. | On<br>Off | Off | `Show time axis (dated trees)` is **On** |
| `Guide line color` |  | Color | <img src="img/colors/9A9A9A.svg" alt="#9A9A9A" align="absmiddle"> #9A9A9A | `Show time axis (dated trees)` is **On**, `Guide lines at each label` is **On** |
| `Guide line style` |  | Solid<br>Dashed<br>Dotted | Dashed | `Show time axis (dated trees)` is **On**, `Guide lines at each label` is **On** |
| `Guide line width` |  | 0.05 to 20 px | 0.6 px | `Show time axis (dated trees)` is **On**, `Guide lines at each label` is **On** |
| `Guide dash length` |  | 1 to 20 px | 3 px | `Show time axis (dated trees)` is **On**, `Guide lines at each label` is **On**, `Guide line style` is **Dashed** |
| `Guide gap between dashes or dots` |  | 1 to 20 px | 3 px | `Show time axis (dated trees)` is **On**, `Guide lines at each label` is **On**, `Guide line style` is not **Solid** |

### › Geologic time scale

Boundaries follow the GSA Geologic Time Scale v. 6.0.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Show geologic boxes with official colors` | Adds the geologic time scale under the axis, with the colors of the International Commission on Stratigraphy. | On<br>Off | Off | `Show time axis (dated trees)` is **On** |
| `Position` | Below or above the tree. The boxes take their axis (line, ticks, ages and title) with them, and a second axis can go on the other side. | Bottom<br>Top | Bottom | The geologic time scale is shown, rectangular trees |
| `Ticks and ages with the boxes` | Off leaves the colored boxes alone, without the line, ticks, ages and title of the axis. | On<br>Off | On | The geologic time scale is shown |
| `Axis title with the boxes` | Off takes the title of the axis away while the boxes are shown. | On<br>Off | On | The geologic time scale is shown, `Ticks and ages with the boxes` is **On** |
| `Eras`<br>`Periods`<br>`Epochs`<br>`Ages (stages)` | Rows of the time scale to show. | On<br>Off | Off | `Show time axis (dated trees)` is **On**, `Show geologic boxes with official colors` is **On** |
| `Row height` |  | 4 to 40 px | 14 px | `Show time axis (dated trees)` is **On**, `Show geologic boxes with official colors` is **On** |
| `Show names that fit` | Writes the name of each unit when there is room. | On<br>Off | On | `Show time axis (dated trees)` is **On**, `Show geologic boxes with official colors` is **On** |
| `Name size` |  | 1 to 60 px | 8 px | `Show time axis (dated trees)` is **On**, `Show geologic boxes with official colors` is **On**, `Show names that fit` is **On** |
| `Box border width` |  | 0 to 10 px | 0.5 px | `Show time axis (dated trees)` is **On**, `Show geologic boxes with official colors` is **On** |
| `Box border color` |  | Color | <img src="img/colors/333333.svg" alt="#333333" align="absmiddle"> #333333 | `Show time axis (dated trees)` is **On**, `Show geologic boxes with official colors` is **On**, `Box border width` is **On** |
| `Tree background`¹ | Shades the area behind the tree by geologic interval, or marks intervals of your own. | None<br>Colors<br>Stripes<br>Custom | None | `Show time axis (dated trees)` is **On** |
| `Background intervals` | Intervals used to shade the background. | Era<br>Period<br>Epoch<br>Age<br>Ticks | Period | `Show time axis (dated trees)` is **On**, `Tree background` is **Colors** or **Stripes** |
| `Intervals` | Intervals of your own, written as ages joined by a dash and separated by commas, as `66-56, 201.4-145`, with an optional color after a colon: `66-56:#F2A65A`. | Text |  | `Show time axis (dated trees)` is **On**, `Tree background` is **Custom** |
| `Draw as` | A band of color over each interval, lines at its two limits, or both. | Band<br>Lines<br>Both | Band | `Show time axis (dated trees)` is **On**, `Tree background` is **Custom** |
| `Band color` | The color of the intervals without one of their own. | Color | <img src="img/colors/8C8C8C.svg" alt="#8C8C8C" align="absmiddle"> #8C8C8C | `Show time axis (dated trees)` is **On**, `Tree background` is **Custom**, `Draw as` is not **Lines** |
| `Background opacity` |  | 0.05 to 1 | 0.25 | `Show time axis (dated trees)` is **On**, `Tree background` is not **None** |
| `Line color` | The lines at the limits of the custom intervals. | Color | <img src="img/colors/555555.svg" alt="#555555" align="absmiddle"> #555555 | `Show time axis (dated trees)` is **On**, `Tree background` is **Custom**, `Draw as` is not **Band** |
| `Line width` |  | 0.05 to 20 px | 1 px | `Show time axis (dated trees)` is **On**, `Tree background` is **Custom**, `Draw as` is not **Band** |
| `Line style` |  | Solid<br>Dashed<br>Dotted | Dashed | `Show time axis (dated trees)` is **On**, `Tree background` is **Custom**, `Draw as` is not **Band** |
| `Extend the background and guide lines down to the axis` | The shading and guides reach the axis instead of stopping at the tree. | On<br>Off | Off | **Rectangular** layout, `Show time axis (dated trees)` is **On**, `Tree background` is not **None**, `Guide lines at each label` is **On** |

¹ **Colors** uses the official colors of the intervals, **Stripes** alternates light gray bands, and **Custom** marks intervals of your own. **Custom** and the background intervals are not shown together.  

### › Second axis

A plain second axis with the same ages but its own ticks, for example every 10 above an axis every 50, on either side of the tree.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Show a second axis` |  | On<br>Off | Off | `Show time axis (dated trees)` is **On**, rectangular trees |
| `Position` |  | Bottom<br>Top | Top | `Show a second axis` is **On** |
| `Every (0 for automatic)` | The interval between its ages. | 0 and up | 0 | `Show a second axis` is **On** |
| `Minor ticks between` |  | 0 to 9 | 0 | `Show a second axis` is **On** |
| `Decimals (−1 for automatic)` |  | −1 to 6 | −1 | `Show a second axis` is **On** |
| `Title` |  | Text |  | `Show a second axis` is **On** |
| `Distance from the previous element` | Space between the second axis and what is already on its side. | 0 to 200 px | 8 px | `Show a second axis` is **On** |

### › Time highlights

Lines at an age and ranges between two ages, drawn over the time axis and behind the tree, without changing the axis. Each has its ages (as the axis gives them) and color, and a line also its width and style. They can be hidden, reordered (higher ones in front) and removed. On circular and fan trees, a line is a ring and a range a band.

| Option | Description | Values | Default | Appears when |
|---|---|---|---|---|
| `Reach down to the axis` | All the lines and ranges go down to the axis instead of stopping at the last tip. | On<br>Off | Off |  |
| `Reach up to the top of the highlights of clades` | All the lines and ranges go up to the top of the highlights of clades, such as one with its name inside, instead of stopping at the first tip. | On<br>Off | Off |  |

## Ancestral reconstructions

Ancestral states from SIMMAP files, shown as pie charts on the nodes and colored branches. Several SIMMAP files can be attached, and one is shown at a time.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `SIMMAP` | The SIMMAP shown, among those attached. A SIMMAP just added is shown. | One of the SIMMAP files attached | The last one added | A SIMMAP file is attached |
| `States` | Colors of the states found in the SIMMAP maps, each listed as *State: name*. Each SIMMAP keeps its own colors. The legend shows the names of the states alone. | One color per state found in the maps |  | A SIMMAP file is attached |
| `Show the reconstructions` | Hides or shows the pies, branch colors, values and legend of the SIMMAP at once. Each tab keeps its own SIMMAP files. | On<br>Off | On | A SIMMAP is attached |
| `Show pies on the nodes` | Pie charts with the probability of each state. | On<br>Off | On |  |
| `Pie border`, `Border color` and `Border width` | The border of the pies: that of the node dots (as set in **Nodes**), none, or their own. The legend takes it too. | As the node dots<br>None<br>Solid<br>Dashed<br>Dotted, a color, 0.05 to 20 px | As the node dots | `Show pies on the nodes` is **On** |
| `Show on`¹ | Which nodes get pies. | All nodes<br>Internal<br>Tips | Internal | `Show pies on the nodes` is **On** |
| `Place` | Pies on the node, or in the middle of the branch that leads to it. | On the node<br>Middle of the branch | On the node | `Show pies on the nodes` is **On** |
| `Group the small slices` | Joins the least probable states into one slice. | On<br>Off | Off |  |
| `Group the slices below` | States under this probability are grouped. | 1 to 50% | 10% | `Group the small slices` is **On** |
| `Color of the group`² |  | Color | <img src="img/colors/D9D9D9.svg" alt="#D9D9D9" align="absmiddle"> #D9D9D9 | `Group the small slices` is **On** |

¹ Size, border and opacity of the pies are set in Nodes. A pie replaces any dot or support circle on its node.  
² The slices below the threshold are joined into one slice of this color, in the pies and on the branches, the legend calls it "Other". The legend lists it only when the figure shows it, as a slice of at least 1% of a pie or a stretch of branch.  

### › Branches

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Color the branches` | Paints the states along each branch, from the SIMMAP maps. | No<br>Maximum a posteriori<br>Most probable states<br>Probability gradient | No |  |
| `Ignore changes shorter than` | Short changes of state are merged into their neighbors. | 1 to 50% | 10% | `Color the branches` is **Maximum a posteriori** |
| `Dominance threshold`¹ | Probability a state needs to be drawn alone. | 1 to 100% | 50% | `Color the branches` is **Most probable states** |
| `Exclusion threshold`² | Probability a state needs to appear when none dominates. | 0 to 100% | 25% | `Color the branches` is **Most probable states** |
| `Stripe length` | Length of the stripes when several states share a stretch. | 1 to 20 px | 3 px | `Color the branches` is **Most probable states** |
| `Show a legend` |  | On<br>Off | On |  |

¹ Each branch is split into short stretches, and each stretch is drawn with the states whose posterior probability there reaches this threshold. With 50%, a state present in at least half of the maps is drawn alone.  
² Used only where no state reaches the dominance threshold. There, every state at or above this threshold is drawn, alternating as stripes, and the less probable ones are left out. When no state reaches it either, the most probable state is drawn. 

## Attachments

Tables (CSV or TSV) and other files that add data to the tree, matched to tips and internal nodes by name. When another tree is opened, tree2go says how many of its tips each file matches, and asks whether to keep them. Projects can be saved with or without the attached files.

Attached tables are never used automatically. Every plot and every style drawn from a table starts on None until you choose it, so a table that matches a tree by chance (a tip, or support values read as names of internal nodes) changes nothing.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Add file` | Adds data tables to the tree, as CSV, TSV or text files whose first column holds the names. It also takes FASTA alignments, which are listed with the other files and shown from Side plots, Alignment. | File |  |  |
| `Table list` | The attached tables, with how many names of each one match the tree and a button to remove it. | List |  | A table is added |
| `SIMMAP files` | Stochastic character maps (phytools `make.simmap`), recognized from their content when added with `Add file`. Each one is listed with how many internal nodes of the tree it finds and a button to remove it, and is chosen in Ancestral reconstructions. | File |  |  |
| `MCMC log` | Posterior of each sampled tree, needed for the MAP tree. Use the BEAST2 `.log` or the MrBayes `.p` file, for trees from several runs, the `.p` file of each run, which can be chosen together. | File |  | A trees file is open |

## Side plots

Bars, categories and a heatmap drawn next to the tips, from the attached tables. Their options appear once a table that matches the tree is chosen.

### › Layers

The side plots are layers next to the tips. The first in the list is the nearest to the tree, and each starts where the one before it ends. A hidden layer keeps its settings but takes no room. Layers that are not used, or that the layout does not draw (the alignment and the heatmap on circular and fan trees), are marked as such. On circular and fan trees the clade name bars always go around the outside.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Layers` | The order of the side plots from the tips outward, and which ones are shown. | Alignment<br>Bars<br>Categories<br>Heatmap<br>Clade names | Alignment > Bars > Categories > Heatmap > Clade names | Always |

### › Bars

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Table (bars)` | Table with the values to draw as bars. | A table that matches the tree | None | A table is attached |
| `Columns (bars)` | Numeric columns drawn as bars, each with its color. | List |  | A table is chosen for the bars |
| `Width of the bar area` | Room for the longest bar. | 20 to 600 px | 150 px | A table is chosen for the bars |
| `Distance from the previous element` | Space between the bars and the layer before it in `Layers`. Changing it moves the bars and every layer after it together, as one block, and making it smaller brings them back the same way. | 0 to 200 px | 12 px | A table is chosen for the bars |
| `Bar thickness` | Share of the row each bar takes. | 10 to 100% | 70% | A table is chosen for the bars |
| `Bar opacity` |  | 5 to 100% | 100% | A table is chosen for the bars |
| `Color the bars by named clade` | Each bar takes the color of the named clade its tip belongs to: the color given to the name bar of the clade, or else its highlight, or else the color of its branches. | On<br>Off | Off | A table is chosen for the bars |
| `Show as proportions` | Stacks the columns as parts of a whole. | On<br>Off | Off | A table is chosen for the bars |
| `Show them as` | Writes the parts as proportions or percentages. | Proportion<br>Percentage | Proportion | A table is chosen for the bars, `Show as proportions` is **On** |
| `Logarithmic scale (log₁₀)` | Draws the bars on a base-10 logarithmic scale, for values of very different sizes. The scale marks the decades, and the values shown are the values themselves. Values of zero or below are not drawn. | On<br>Off | Off | A table is chosen for the bars, with one column, `Show as proportions` is **Off** |
| `Show the values next to the bars` |  | On<br>Off | Off | A table is chosen for the bars, `Show as proportions` is **On** |
| `Value size` |  | 1 to 100 px | 9 px | A table is chosen for the bars, `Show the values next to the bars` is **On**, `Show as proportions` is **On** |
| `Upper limit of the bars` | Value at the end of the bar area, empty uses the highest value. | 0 to 10¹² |  | A table is chosen for the bars |
| `Show a legend` |  | On<br>Off | On | A table is chosen for the bars |

### › Bar scale

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Show a scale under the bars` | Adds an axis with the values of the bars. | On<br>Off | On | A table is chosen for the bars, **Rectangular** layout |
| `Distance from the bars` |  | 0 to 60 px | 4 px | A table is chosen for the bars, **Rectangular** layout, `Show a scale under the bars` is **On** |
| `Line width` |  | 0.2 to 4 px | 0.8 px | A table is chosen for the bars, **Rectangular** layout, `Show a scale under the bars` is **On** |
| `Number distance from the line` |  | 0 to 30 px | 2 px | A table is chosen for the bars, rectangular layout, `Show a scale under the bars` is **On** |
| `Tick length` |  | 0 to 12 px | 4 px | A table is chosen for the bars, **Rectangular** layout, `Show a scale under the bars` is **On** |
| `Number size` |  | 1 to 100 px | 9 px | A table is chosen for the bars, **Rectangular** layout, `Show a scale under the bars` is **On** |
| `Color` |  | Color | <img src="img/colors/333333.svg" alt="#333333" align="absmiddle"> #333333 | A table is chosen for the bars, rectangular layout, `Show a scale under the bars` is **On** |

### › Categories

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Table (categories)` | Table with the categories to draw as shapes. | A table that matches the tree | None | A table is attached |
| `Values` | Presence/Absence: 0 or "Absence" is absent, and 1, "Presence" or any other number above 0 is present, whatever the capitals. The legend keeps the word of the table. A column with other words, or with numbers and letters mixed, is one of several states and is not drawn in this mode. Several states: each column has its own states, each with its own color, and its own legend. Empty cells and missing values (NA, ? and -) are not drawn. The mode applies to the whole table. | Presence/Absence<br>Several states | Presence/Absence | A table is chosen for the categories |
| `Columns (categories)` | Columns drawn as shapes. With several states they have no color of their own, and the `Colors of` card picks a column to set the colors of its states. | List |  | A table is chosen for the categories |
| `Shape` |  | Squares<br>Circles | Squares | A table is chosen for the categories |
| `Size` |  | 4 to 40 px | 10 px | A table is chosen for the categories |
| `Space between columns` |  | 0 to 40 px | 3 px | A table is chosen for the categories |
| `Distance from the previous element` | Space between the categories and the layer before it in `Layers`. Changing it moves the categories and every layer after it together, as one block, and making it smaller brings them back the same way. | 0 to 200 px | 12 px | A table is chosen for the categories |
| `Absent shapes` | How absent values are drawn. | Filled<br>Outline only | Filled | A table is chosen for the categories, `Values` is **Presence/Absence** |
| `Absent color` |  | Color | <img src="img/colors/E2E2E2.svg" alt="#E2E2E2" align="absmiddle"> #E2E2E2 | A table is chosen for the categories, `Values` is **Presence/Absence** |
| `Shape border` |  | Solid<br>Dashed<br>Dotted<br>None | None | A table is chosen for the categories |
| `Border color` |  | Color | <img src="img/colors/1F1F1F.svg" alt="#1F1F1F" align="absmiddle"> #1F1F1F | A table is chosen for the categories, `Shape border` is not **None** |
| `Border width` |  | 0.05 to 50 px | 1 px | A table is chosen for the categories, `Shape border` is not **None** |
| `Number of dashes or dots` |  | 1 to 60 | 12 | A table is chosen for the categories, `Shape border` is **Dashed** or **Dotted** |
| `Squares follow the circle` | On circular and fan trees, draws each square as a ring sector, so the cells of a tip make one band. | On<br>Off | On | A table is chosen for the categories, `Shape` is **Squares**, **Circular** or **Fan** layout |
| `Width of the bands` | The share of the space of each tip that its band takes. At 100%, each column becomes a ring. | 1 to 100% | Auto | A table is chosen for the categories, `Shape` is **Squares**, `Squares follow the circle` is **On**, **Circular** or **Fan** layout |
| `Turn circular and fan trees inside out` | Puts the tree outside and the categories inside the circle. | On<br>Off | Off | A table is chosen for the categories, **Circular** or **Fan** layout |
| `Show a legend` | One entry per column, in its color and shape, and one for the absent shapes. | On<br>Off | On | A table is chosen for the categories |
| `Show the column titles` |  | On<br>Off | On | A table is chosen for the categories, **Rectangular** layout |
| `Title angle` | The same angle as the titles of the heatmap by default. Each title can be renamed with a double click, or from its `Right-click` menu. | 0 to 90° | 45° | A table is chosen for the categories, **Rectangular** layout, `Show the column titles` is **On**, `Orientation` is not **Vertical** |
| `Title typeface` |  | Same as the labels |  | A table is chosen for the categories, **Rectangular** layout, `Show the column titles` is **On** |
| `Titles in bold` |  | On<br>Off | Off | A table is chosen for the categories, **Rectangular** layout, `Show the column titles` is **On** |
| `Titles in italic` |  | On<br>Off | Off | A table is chosen for the categories, **Rectangular** layout, `Show the column titles` is **On** |
| `Title size` |  | 1 to 100 px | 10 px | A table is chosen for the categories, **Rectangular** layout, `Show the column titles` is **On** |
| `Title distance` |  | 0 to 40 px | 6 px | A table is chosen for the categories, **Rectangular** layout, `Show the column titles` is **On** |
| `Title color` |  | Color | <img src="img/colors/333333.svg" alt="#333333" align="absmiddle"> #333333 | A table is chosen for the categories, **Rectangular** layout, `Show the column titles` is **On** |

### › Heatmap

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Table (heatmap)` | Table with the values of the heatmap. | A table that matches the tree | None | A table is attached |
| `Columns (heatmap)` | Numeric columns, one column of colored cells each. | List |  | A table is chosen for the heatmap |
| `Color scale` | One color scale per column, or one for all columns. | Each column<br>All columns | Each column | A table is chosen for the heatmap |
| `Low values` |  | Color | <img src="img/colors/2C7BB6.svg" alt="#2C7BB6" align="absmiddle"> #2C7BB6 | A table is chosen for the heatmap |
| `Use a middle color` | Adds a third color for values in the middle of the range. | On<br>Off | On | A table is chosen for the heatmap |
| `Middle values` |  | Color | <img src="img/colors/FFFFBF.svg" alt="#FFFFBF" align="absmiddle"> #FFFFBF | A table is chosen for the heatmap, `Use a middle color` is **On** |
| `High values` |  | Color | <img src="img/colors/D7191C.svg" alt="#D7191C" align="absmiddle"> #D7191C | A table is chosen for the heatmap |
| `Leave missing values empty` | Missing values get their own color. | On<br>Off | Off | A table is chosen for the heatmap |
| `Missing values` |  | Color | <img src="img/colors/E5E5E5.svg" alt="#E5E5E5" align="absmiddle"> #E5E5E5 | A table is chosen for the heatmap, `Leave missing values empty` is **Off** |
| `Cell width` |  | 2 to 60 px | 14 px | A table is chosen for the heatmap |
| `Cell height` | Share of the row each cell takes. | 0.1 to 1 × row | 0.9 × row | A table is chosen for the heatmap |
| `Space between columns` |  | 0 to 20 px | 1 px | A table is chosen for the heatmap |
| `Distance from the previous element` | Space between the heatmap and the layer before it in `Layers`. Changing it moves the heatmap and every layer after it together, as one block, and making it smaller brings them back the same way. | 0 to 100 px | 10 px | A table is chosen for the heatmap |
| `Column titles` | The names of the columns above the heatmap. Each one can be renamed from its `Right-click` menu or with a double click, only the title shown changes. | On<br>Off | On | A table is chosen for the heatmap |
| `Title angle` |  | 0 to 90° | 45° | A table is chosen for the heatmap, `Column titles` is **On**, `Orientation` is not **Vertical** |
| `Title size` |  | 1 to 100 px | 9 px | A table is chosen for the heatmap, `Column titles` is **On** |
| `Title color` |  | Color | <img src="img/colors/333333.svg" alt="#333333" align="absmiddle"> #333333 | A table is chosen for the heatmap, `Column titles` is **On** |
| `Show legend` | With one column, the legend shows its values, with several, Low and High (one scale for all of them). Its texts can be changed from its `Right-click` menu. | On<br>Off | On | A table is chosen for the heatmap |

### › Alignment

A sequence alignment (FASTA) next to the tips, matched by name. The cells are as tall as the rows, so the width decides how many sites fit. When they do not fit, the rows become a barcode where each column is compared with its most common residue. Protein alignments are detected automatically and colored by chemistry, in eight groups as in the Clustal scheme.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Alignment` | The alignment shown next to the tips, among the ones loaded in Attachments. A loaded alignment is not shown until it is chosen here. | None<br>The alignments loaded | None | An alignment is loaded |
| `From site` |  | 1 to the length | 1 bp | `Alignment` is not **None** |
| `To site` |  | 1 to the length | Last bp | `Alignment` is not **None** |
| `Width` | Space for the alignment, which sets how many sites fit as squares. | 20 to 2000 px | 300 px | `Alignment` is not **None** |
| `Cell size (% of the row)` |  | 20 to 100% | 100% | `Alignment` is not **None** |
| `Distance from the previous element` | Space between the alignment and the layer before it in `Layers`. Changing it moves the alignment and every layer after it together, as one block, and making it smaller brings them back the same way. | 0 to 200 px | 10 px | `Alignment` is not **None** |
| `Site numbers` |  | On<br>Off | On | `Alignment` is not **None** |
| `Place` | Site numbers above or below the alignment. | Above<br>Below | Above | `Alignment` is not **None**, `Site numbers` is **On** |
| `Every (sites, 0 for automatic)` | How many sites between two numbers. | 0 to 100000 | 0 (automatic) | `Alignment` is not **None**, `Site numbers` is **On** |
| `Text size` |  | 4 to 40 px | 8 px | `Alignment` is not **None**, `Site numbers` is **On** |
| `Space between numbers and ticks` |  | 0 to 40 px | 2 px | `Alignment` is not **None**, `Site numbers` is **On** |
| `Tick length` |  | 0 to 30 px | 4 px | `Alignment` is not **None**, `Site numbers` is **On** |
| `Color of numbers and ticks` |  | Color | <img src="img/colors/555555.svg" alt="#555555" align="absmiddle"> #555555 | `Alignment` is not **None**, `Site numbers` is **On** |
| `Letters in the cells (when large enough)` |  | On<br>Off | On | `Alignment` is not **None** |
| `Show bases like the most common as dots` and `Color of the dots` | With one square per base, the bases like the most common one of their site are drawn as a dot, with no background, so only those that differ stand out (. . A . . T). Gaps keep their color. | On<br>Off, a color | Off, gray | `Alignment` is not **None**, the sites shown fit as one square per base (not a barcode) |
| `Adenine (A)` |  | Color | <img src="img/colors/5CB85C.svg" alt="#5CB85C" align="absmiddle"> #5CB85C | `Alignment` is not **None**, a DNA alignment |
| `Cytosine (C)` |  | Color | <img src="img/colors/4A86C5.svg" alt="#4A86C5" align="absmiddle"> #4A86C5 | `Alignment` is not **None**, a DNA alignment |
| `Guanine (G)` |  | Color | <img src="img/colors/F0AD4E.svg" alt="#F0AD4E" align="absmiddle"> #F0AD4E | `Alignment` is not **None**, a DNA alignment |
| `Thymine (T) or uracil (U)` |  | Color | <img src="img/colors/D9534F.svg" alt="#D9534F" align="absmiddle"> #D9534F | `Alignment` is not **None**, a DNA alignment |
| `Hydrophobic (A, I, L, M, F, W, V)` |  | Color | <img src="img/colors/80A0F0.svg" alt="#80A0F0" align="absmiddle"> #80A0F0 | `Alignment` is not **None**, a protein alignment |
| `Positive (K, R)` |  | Color | <img src="img/colors/F01505.svg" alt="#F01505" align="absmiddle"> #F01505 | `Alignment` is not **None**, a protein alignment |
| `Negative (D, E)` |  | Color | <img src="img/colors/C048C0.svg" alt="#C048C0" align="absmiddle"> #C048C0 | `Alignment` is not **None**, a protein alignment |
| `Polar (N, Q, S, T)` |  | Color | <img src="img/colors/15C015.svg" alt="#15C015" align="absmiddle"> #15C015 | `Alignment` is not **None**, a protein alignment |
| `Cysteine (C)` |  | Color | <img src="img/colors/F08080.svg" alt="#F08080" align="absmiddle"> #F08080 | `Alignment` is not **None**, a protein alignment |
| `Glycine (G)` |  | Color | <img src="img/colors/F09048.svg" alt="#F09048" align="absmiddle"> #F09048 | `Alignment` is not **None**, a protein alignment |
| `Proline (P)` |  | Color | <img src="img/colors/C0C000.svg" alt="#C0C000" align="absmiddle"> #C0C000 | `Alignment` is not **None**, a protein alignment |
| `Aromatic (H, Y)` |  | Color | <img src="img/colors/15A4A4.svg" alt="#15A4A4" align="absmiddle"> #15A4A4 | `Alignment` is not **None**, a protein alignment |
| `Other or ambiguous` |  | Color | <img src="img/colors/B0B0B0.svg" alt="#B0B0B0" align="absmiddle"> #B0B0B0 | `Alignment` is not **None** |
| `Gaps and missing data` |  | Color | <img src="img/colors/F2F2F2.svg" alt="#F2F2F2" align="absmiddle"> #F2F2F2 | `Alignment` is not **None** |
| `Barcode: as the most common` |  | Color | <img src="img/colors/C8C8C8.svg" alt="#C8C8C8" align="absmiddle"> #C8C8C8 | `Alignment` is not **None**, more sites than fit |
| `Barcode: different` |  | Color | <img src="img/colors/1F1F1F.svg" alt="#1F1F1F" align="absmiddle"> #1F1F1F | `Alignment` is not **None**, more sites than fit |

## Legends

Placement and look of every legend or scale bar. Hover an element on the canvas and click its lock to move it by hand, and click it again to lock it where it is. `Back to its automatic place`, in the `Right-click` menu of a legend, returns it to the stack, or every selected legend with several selected. `Right-click` it to rewrite its texts.

Several legends selected with `Shift` + click can be grouped with `Ctrl+G` or from their `Right-click` menu, and then move, lock, resize and are selected as one. Resizing one resizes all of them by the same factor, with the room between them. `Ctrl+Shift+G` or `Ungroup` in the menu breaks the group. While a legend is dragged or resized from a corner, pink lines show when its edges or middle line up with another legend, and it snaps to them. Two legends of the same width or height get a line on each edge. The distances of a selected item show in blue to the tree and in purple to the other legends and the scale bar. When a side has both, they leave from a third and two thirds of it.

| Option | Description | Values | Default | Appears when |
|:---|:---|:---|:---|:---|
| `Show legends` | Shows or hides every legend of the figure. It shows a tick when all are shown, a dash when only some are, and is empty when none are. A click on a dash shows them all. | On<br>Off | On |  |
| List of legends | Every legend of the figure, each with an eye to show or hide it. Hidden legends keep their place and look, and are left out of exports. Groups appear as one frame with their legends inside, under a line with an eye for all of them and a button to ungroup them. | On<br>Off | On | The figure has legends |

### › Place

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Vertical position` | Where the legends sit when they are not placed by hand. | Top<br>Bottom | Bottom |  |
| `Horizontal position` | Where the legends sit when they are not placed by hand. | Left<br>Center<br>Right | Left |  |
| `Move sideways` |  | −400 to 400 px | 0 px |  |
| `Move up or down` |  | −400 to 400 px | 0 px |  |

### › Look

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Text size` |  | 1 to 100 px | 10 px |  |
| `Title size` |  | 1 to 100 px | 10 px |  |
| `Bold titles` |  | On<br>Off | On |  |
| `Symbol size` | Size of the symbols relative to the text. | 0.5 to 3× | 1× |  |
| `Symbol border width` | In the `Right-click` menu of a legend: the width of the border of its symbols. Empty, they take the border of what they stand for, and 0 removes it. | px | Empty |  |
| `Overall size` | In the `Right-click` menu of a legend: all of it larger or smaller in proportion, keeping its layout. It can also be set by dragging a corner of the selected legend. | 10 to 1000% | 100% |  |
| `Space between symbol and text` |  | 0 to 40 px | 8 px |  |
| `Space between rows` |  | 0 to 30 px | 4 px |  |
| `Space between legends` | Space between legends stacked together. | 0 to 60 px | 14 px |  |
| `Text color` |  | Color | <img src="img/colors/333333.svg" alt="#333333" align="absmiddle"> #333333 |  |

## Split into pages

Split a long rectangular tree into pages of the same width, each with a small map of the whole tree. Every page is as wide as everything shown beside the rows of the tree (tip names, side plots, clade names) and the time axis with its geologic scale, and the last page takes the time axis below it.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Pages` | The pages made so far, from top to bottom. | List |  | The tree has pages |
| `Split the rest into pages` | Makes pages for every row that has none. Offered once there is a page. |  |  |  |
| `Split the tree into … pages` | Splits the whole tree into this number of pages. | Number | 2 |  |
| `Save pages as PDF` | One PDF with a page per section. |  |  | The tree has pages |
| `PNG (.zip)`<br>`SVG (.zip)` | One image per page, in a `.zip`. |  |  | The tree has pages |

### › Look

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Page box on the canvas` | Color of the page frames on screen (for visualization only, they are not exported). | Color | <img src="img/colors/27408B.svg" alt="#27408B" align="absmiddle"> #27408B | **Rectangular** layout, the tree has pages |
| `Repeat the time axis under each page` | Each page gets its own copy of the axis. | On<br>Off | On | **Rectangular** layout, the tree has pages, `Show time axis (dated trees)` is **On** |
| `Include the title, legends and scale bar` | The first page gets the title and the last one the legends and scale bar. | On<br>Off | Off | **Rectangular** layout, the tree has pages |
| `Extra width on the left` | Widens every page to the left, the same for all. | −200 to 600 px | 0 px | **Rectangular** layout, the tree has pages |
| `Extra width on the right` | Widens every page to the right, the same for all. | −200 to 600 px | 0 px | **Rectangular** layout, the tree has pages |

### › Tree map

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Show a map of the whole tree on each page` | A small tree with the rows of the page highlighted. | On<br>Off | On | **Rectangular** layout, the tree has pages |
| `Map width` |  | 20 to 300 px | 60 px | **Rectangular** layout, the tree has pages, `Show a map of the whole tree on each page` is **On** |
| `Map height` |  | 20 to 600 px | 120 px | **Rectangular** layout, the tree has pages, `Show a map of the whole tree on each page` is **On** |
| `Space to the tree` | Space between the map and the tree. | 0 to 200 px | 24 px | **Rectangular** layout, the tree has pages, `Show a map of the whole tree on each page` is **On** |
| `Line width` |  | 0.1 to 10 px | 0.8 px | **Rectangular** layout, the tree has pages, `Show a map of the whole tree on each page` is **On** |
| `Tree color` |  | Color | <img src="img/colors/BDBDBD.svg" alt="#BDBDBD" align="absmiddle"> #BDBDBD | **Rectangular** layout, the tree has pages, `Show a map of the whole tree on each page` is **On** |
| `Color of the rows on the page` |  | Color | <img src="img/colors/C8553D.svg" alt="#C8553D" align="absmiddle"> #C8553D | **Rectangular** layout, the tree has pages, `Show a map of the whole tree on each page` is **On** |
| `Mark the rows on the page with` | How the rows of the page stand out on the map. | Branch color<br>Color and background | `Color of the rows on the page` | **Rectangular** layout, the tree has pages, `Show a map of the whole tree on each page` is **On** |

## Geography

Maps for the figure, from a file of your own or downloaded, with the records of a table drawn on them. Each map is an image drawn behind the tree, and its `Right-click` menu sets its lines, fill, the area shown, its scale, frame, background and coordinates. With its proportions unlocked, the frame takes any shape and the map fills it without stretching. With the map selected, `Ctrl` + drag moves its view and `Ctrl` + scroll zooms. The options below `Map` belong to the map chosen there. Points on GPlates coastline maps are reconstructed to the age and plate model of the map. The map and its points must use the same coordinate system, both in degrees (WGS84) or both in the same planar system (meters), and tree2go warns when they may not match.

### › Add a map

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Map from a shapefile…` | Reads a `.shp` file, or a `.zip` with its `.shp`, `.dbf` and `.prj`. Very detailed maps are simplified as they load. |  |  | Always |
| `Load from Natural Earth` | Downloads one layer (land, countries or coastlines) at the resolution chosen, as a map. Once loaded, the map is kept in the app, and in projects saved with their attached files. | 1:110 million<br>1:50 million<br>1:10 million<br>Land<br>Countries<br>Coastlines | 1:110 million, land | Internet connection available |
| `Load the Coastlines of the past (GPlates)` | Downloads the coastlines of an age and a plate model as a map (0 to 1000 Ma). Its points are reconstructed to the same age and model. | Scotese 2016 (PALEOMAP)<br>Müller et al. (2019)<br>Merdith et al. (2021) | 50 Ma, Scotese 2016 (PALEOMAP) | Internet connection available |
| `Maps loaded` | Every map loaded, with its number of shapes and its units. A map deleted from the figure stays loaded and can be shown again or added as a new copy. |  |  | A map is loaded |

### › Map

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Map` | The map whose options are shown below. | None<br>The maps on the figure | The last one added | Always |
| `Projection (maps in degrees)` | How a map in degrees, and its points, are drawn on the plane. Maps in a planar system are drawn as they are. | Equal Earth (EPSG:8857)<br>Equirectangular (EPSG:4326)<br>Mercator (EPSG:3857)<br>Mollweide (ESRI:54009) | Equal Earth (EPSG:8857) | A map is on the figure |

### › Coordinates of a map

From the `Right-click` menu of a map you can add ticks with their coordinates on the chosen edges. In degrees, they follow the projection and the view, and where they would overlap only those with room are written.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Edges` | Where the coordinates go. | Bottom<br>Left<br>Top<br>Right | None | Always |
| `Longitudes every` and `Latitudes every` (0 for automatic) | Degrees between two ticks, one interval for each axis (`X every` and `Y every`, in its units, on a planar map). | 0 and up | 0 | An edge is chosen |
| `Format` | 45.50°W, −45.50° (the sign gives the side), 45°30′W or 45°30′00″W. Longitudes past 180° are written as the meridian they are (190°W as 170°E). | Degrees (N, S, E, W)<br>Degrees (+ and −)<br>Degrees and minutes (DM)<br>Degrees, minutes and seconds (DMS) | Degrees | An edge is chosen, a map in degrees |
| `Decimals` |  | 0 and up | 0 | An edge is chosen |
| `Tick length` and `Tick width` |  | px | 4 px and 0.8 px | An edge is chosen |
| `Space to the numbers` |  | px | 2 px | An edge is chosen |
| `Text size` and `Color` |  | px<br>Color | 9 px, <img src="img/colors/333333.svg" alt="#333333" align="absmiddle"> #333333 | An edge is chosen |

### › Points

One row per record, with the species in the first column. Records at the same place are drawn once, and larger points are drawn behind smaller ones. With `Info on hover`, a point shows its species, coordinates and number of records. The `Right-click` menu gives the selected points a style of their own (color, size, shape, border).

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Table` | The table of the records. | None<br>The tables attached | None | Always |
| `Longitude (x)` | Found by its name (lon, longitude, x…) unless chosen. | Found by its name<br>The columns of the table | Found by its name | `Table` is chosen |
| `Latitude (y)` | Found by its name (lat, latitude, y…) unless chosen. | Found by its name<br>The columns of the table | Found by its name | `Table` is chosen |
| `Lineages` | All the records, or only those of living or of fossil lineages (as the tips of the tree are found). | All<br>Living<br>Fossils | All | `Table` is chosen |
| `Shape` |  | Circle<br>Square<br>Triangle<br>Diamond<br>Star | Circle | `Table` is chosen |
| `Size` | One size, by how many records a point holds, or by a value. | One size<br>By the number of records<br>By a value | One size | `Table` is chosen |
| `Point size` | With grouping, a grouped point grows with its records, up to `Largest`. | 0.5 to 40 px | 3.5 px | `Table` is chosen, `Size` is **One size** |
| `Value for the size` | A column of the records, a tip annotation of the tree, or a column of another table (by species). | None<br>The columns and annotations found | None | `Table` is chosen, `Size` is **By a value** |
| `Smallest` |  | 0.5 to 40 px | 2.5 px | `Table` is chosen, `Size` is not **One size** |
| `Largest` |  | 0.5 to 60 px | 12 px | `Table` is chosen, `Size` is not **One size**, or with grouping |
| `Show a legend` | A legend of the colors of the points (clades, highlights, categories or a gradient), and one of their sizes when they follow the number of records or a value. | On<br>Off | On | `Table` is chosen |
| `Color` | One color, the color of the named clade of the species, the color of its highlight, a color per category, or a gradient along a value. Species outside any clade, or without a value, are gray. | One color<br>By named clade<br>As the highlight of its clade<br>By a category<br>By a value (gradient) | One color | `Table` is chosen |
| `Point color` |  | Color | <img src="img/colors/C8553D.svg" alt="#C8553D" align="absmiddle"> #C8553D | `Table` is chosen, `Color` is **One color** |
| `Value for the color` | Works like the value for the size but is independent of it, so the color and the size can follow different values. | None<br>The columns and annotations found | None | `Table` is chosen, `Color` is **By a category** or **By a value** |
| `Palette` |  | The palettes of the app | Viridis | `Table` is chosen, `Color` is **By a value** |
| `Reverse the colors` |  | On<br>Off | Off | `Table` is chosen, `Color` is **By a value** |
| `Opacity` |  | 5 to 100% | 85% | `Table` is chosen |
| `Border color` |  | Color | <img src="img/colors/FFFFFF.svg" alt="#FFFFFF" align="absmiddle"> #FFFFFF | `Table` is chosen |
| `Border width` |  | 0 to 5 px | 0.6 px | `Table` is chosen |
| `Clear the styles of single points` | Every point follows the panel again. |  |  | `Table` is chosen |

### › Lines to the tips

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Join each tip to its points` | One line from each tip to every point holding a record of its species, on any layout of the tree. The lines follow the map when it moves, pass under the names of the tree and over their map. | On<br>Off | Off | `Table` is chosen |
| `From` |  | The tip<br>The end of its name | The tip | `Table` is chosen, `Join each tip to its points` is **On** |
| `Line color` | One color, or the color of the point each line goes to. | One color<br>As its point | One color | `Table` is chosen, `Join each tip to its points` is **On** |
| `Color of the lines` |  | Color | <img src="img/colors/8A8F98.svg" alt="#8A8F98" align="absmiddle"> #8A8F98 | `Table` is chosen, `Line color` is **One color** |
| `Line width` |  | 0.1 to 6 px | 0.6 px | `Table` is chosen, `Join each tip to its points` is **On** |
| `Line opacity` |  | 5 to 100% | 70% | `Table` is chosen, `Join each tip to its points` is **On** |
| `Line style` |  | Solid<br>Dashed<br>Dotted | Solid | `Table` is chosen, `Join each tip to its points` is **On** |

### › Grouping

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Neighborhood radius (map units, 0 for none)` | Records closer than this become one point. It uses the map units, so degrees for maps in degrees, and otherwise the units of the planar system (usually meters). | 0 and up | 0 | `Table` is chosen |
| `Number of records on grouped points` |  | On<br>Off | On | `Table` is chosen, `Neighborhood radius` is above 0 |
| `Color of groups with several colors` | A grouped point whose records have different colors takes this one. | Color | <img src="img/colors/9AA0A6.svg" alt="#9AA0A6" align="absmiddle"> #9AA0A6 | `Table` is chosen, `Neighborhood radius` is above 0 |

## Images and visual elements

Pictures (PNG or JPG) placed on the page¹.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Add image` | Places a PNG or JPG on the page, for example a silhouette. |  |  |  |
| `Add label` | A text placed anywhere on the figure, exported as text. `Right-click` it to write it and choose its size, color, bold, italic, typeface, background, corner rounding, border and padding (top, right, bottom, left, as `4, 14` or `2, 20, 2, 4`). |  |  | A tree is loaded |
| `Add density plot` | A density plot (or histogram) of a value of the tree, its annotations or a table. `Right-click` it to choose the values and its look. Its fill can follow the colors of the branches or the dots. |  |  | A tree is loaded |
| `Add LTT plot` | A lineages-through-time plot of a tree with ages. It counts lineages cumulatively or alive at each time, and can hold several lines, each for the whole tree or a clade, with or without fossils. `Right-click` it to add lines and change its look. |  |  | A tree is loaded |
| `Draw arrow` | An arrow that points at something. Its ends can be anchored to nodes, tip names, clade name bars or any point of an image or other visual element, and then follow it. `Right-click` it for its look. |  |  | A tree is loaded |
| `Image list` | Click a row to select its image. |  |  | An image is added |
| `Replace` | Swaps the picture, keeping its place and width. |  |  | An image is added |
| `Remove` |  |  |  | An image is added |

¹ Drag an image to move it, a corner to resize it, or just outside a corner to rotate it. `Right-click` it for position, shape, size, opacity, rotation, mirror, layer and alignment. Dotted guides show the distance to the nearest branch, label or axis (on circular and fan trees, to the middle of the tree), and a click on a number sets it exactly. On circular and fan trees, a dragged image snaps to the middle of the tree. Arrow keys move it 1 px (10 px with `Shift`).

## Tanglegram

This tree and another one face to face, their tips joined by lines. The second tree is another tab, with its own look, so it can be a tree of the set, another file, or a copy of this tree. Both trees must have the same tips.

It needs a rectangular tree that is not turned, with the space to its right free of side plots, clade name bars and images. The note says what is in the way.

`Untangle` turns the nodes of the second tree (or of both) one by one, keeping each turn that lowers the number of crossing lines, until none lowers it any more. It writes how many crossings there were and are left.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Show a tanglegram` |  | On<br>Off | Off | The conditions above are met |
| `Second tree` | The tab drawn on the right. | The other tabs | The first other tab | A second tab is open |

### › Lines

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `From` | Where the lines start and end, at the end of each name (or each tip) on each side. | The names<br>The tips | The names | `Show a tanglegram` is **On** |
| `Color` | One color, or the color of the highlight (or of the branch) each tip is in, on each side. | One color<br>As the highlights<br>As the branches | One color | `Show a tanglegram` is **On** |
| `Where the colors differ` | When both sides have a color and they differ, use a gradient from one to the other, or one neutral color. A tip with a color on one side only takes that color, and one with none the line color. | From one to the other<br>One neutral color | From one to the other | `Color` is not **One color** |
| `Width`, `Opacity` and `Style` |  | px, %<br>Solid, Dashed, Dotted | 0.8 px, 80 %, Solid | `Show a tanglegram` is **On** |
| `Dash length` | The length of each dash of the lines. Empty, it follows the width of the lines. | 0.1 to 200 px | Auto | `Show a tanglegram` is **On**, `Style` is **Dashed** |
| `Gap between dashes or dots` | Empty, it follows the width of the lines. | 0.1 to 200 px | Auto | `Show a tanglegram` is **On**, `Style` is **Dashed** or **Dotted** |
| `Curvature (0 for straight)` | Bends the lines into an S. | 0 to 100 % | 0 | `Show a tanglegram` is **On** |

`Right-click` a line to give it a color, width or style of its own.

### › Placement

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Distance between the trees` | The room for the lines. | 10 to 2000 px | 140 px | `Show a tanglegram` is **On** |
| `Width (0 as this tree)` |  | 0 to 5000 px | 0 | `Show a tanglegram` is **On** |
| `Names of its tips` | Written facing the lines. | On<br>Off | On | `Show a tanglegram` is **On** |
| `Join the highlights of the same clade` | Joins across the gap a clade highlighted in both trees, with the same tips, by a band in its color, or from one color to the other. | On<br>Off | On | `Show a tanglegram` is **On** |

</details>

<details open class="refgroup">
<summary><strong style="font-size:1.5em">Header menus</strong></summary>

> The header menus handle the work as a whole, such as opening and saving projects and styles, the page settings, and exporting the figure, the tree or its trees.

## Import and Save

The `Import` ▾ and `Save` ▾ menus of the header open or save a project or a style.

| Item | What it holds |
|:---|:---|
| `Project` | The trees and everything that goes with them, including tabs, look, tables, alignments, maps, images and, if chosen, every tree of a set. |
| `Style` | Every option of the left panel that can go to another tree, such as the look of the branches, labels, axes and clade name bars. Options tied to one tree (clades, tables, maps, images) stay out. |

### Saving a project

The window shown when a project is saved.

| Option | Description | Default |
|:---|:---|:---|
| `With the attached files` or `Without them` | With them, anyone who opens the project sees the same figure. Without them, the files have to be attached again after opening it. | With the attached files |
| `With the N trees of the set` | Every tree of the set, so another burn-in, consensus or export of the trees needs no file. Without them, the project keeps the summary tree. | On |
| `Without indentation` | Lighter, still plain text. | On |
| `Compressed` | Much lighter, often many times, but not human-readable. A compressed project ends in `.tree2go.json.gz` and opens as any other. | On |

## Page settings

The `Page settings` menu of the header holds the plot title, the background, the palette, the color blind preview and the lightening of heavy elements, then `Reset styles`, and `Copy style`, the only part that folds.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Plot title` | A title over or under the figure. Its other options appear once it has a text. | Text |  |  |
| `Size` |  | 4 to 300 px | 18 px | `Plot title` is set |
| `Vertical position` |  | Top<br>Bottom | Top | `Plot title` is set |
| `Horizontal position` |  | Left<br>Center<br>Right | Left | `Plot title` is set |
| `Move sideways` and `Move up or down` |  | −400 to 400 px | 0 px | `Plot title` is set |
| `Bold` and `Italic` |  | On<br>Off | On, Off | `Plot title` is set |
| `Color` |  | Color | <img src="img/colors/1F1F1F.svg" alt="#1F1F1F" align="absmiddle"> #1F1F1F | `Plot title` is set |
| `Background color` |  | Color | <img src="img/colors/FFFFFF.svg" alt="#FFFFFF" align="absmiddle"> #FFFFFF |  |
| `Palette` | Colors offered in the menus and for new categories. Colors already in use do not change. | Tree2go<br>Okabe-Ito (color blind safe)<br>Paul Tol bright (color blind safe)<br>Viridis (color blind safe)<br>Inferno (color blind safe)<br>Magma (color blind safe)<br>Plasma (color blind safe)<br>Cividis (color blind safe) | Tree2go |  |
| `Color blind preview` | Shows the figure as seen with a color vision deficiency, on screen only. | Normal vision<br>Deuteranopia (red-green)<br>Protanopia (red-green)<br>Tritanopia (blue-yellow)<br>No color (grayscale) | Normal vision |  |
| `Render optimization` | Draws only what is in view and large enough to be seen, so trees of more than 2,000 tips stay quick. Branches are always drawn, and exports always draw everything. | On<br>Off | On |  |
| `Very thin lines on screen` | Zoomed far out, lines that would vanish are drawn one pixel wide (on screen only), or keep their true width, as they will look in a small print of the figure. | Always visible<br>As exported | Always visible |  |
| `Lighten heavy elements while working`¹ | Shows images, density and LTT plots and maps as light placeholders, to keep the app quick. | On<br>Off | Off |  |

¹ Lightened elements stay in place and can be moved, but not resized. Each shows a gray snapshot of how it last looked, and exports draw them in full. One element can also be lightened or shown again from its `Right-click` menu.

### › Reset styles

`Reset styles`, in `Page settings`, returns every option to its default and removes the look given to single elements. The tree and the attached files are kept, and

### › Copy style

What `Paste style` applies, by groups of properties. It copies the look of each kind of element, never their data, and unticked groups stay as they are.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `Groups of properties` | Branch color, width and line style, node dots, highlights, tip label font, size and color, values on branches and nodes, node bars, clade name bars and data plots | On<br>Off | On | Always |


## Export

In the **Export** menu of the header.

Save the figure, the tree or a style template.

> SVG and PDF files keep the figure as vectors, and gradients are written as real gradients, which programs such as Illustrator read as gradient fills. In PDF, a highlight that fades goes into the color of the background instead of into transparency, which looks the same.

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Appears&nbsp;when&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|:---|:---|:---|:---|:---|
| `SVG`<br>`PDF` | Vector files that stay sharp at any size. A PDF larger than 200 inches on a side is scaled down to fit, still as vectors. |  |  |  |
| `PNG`<br>`TIFF` | Images at the chosen resolution. |  |  |  |
| `Resolution` |  | 36 to 2400 dpi | 300 dpi |  |
| `Units` |  | px<br>cm<br>in | px |  |
| `Width`<br>`Height` | Final size of the figure, changing one keeps the proportions. |  | Natural size |  |
| `Save Newick` | The tree as it is now, with its names, rooting and order. |  |  |  |
| `Save NEXUS` | Same tree, with branch colors for FigTree and its annotations. |  |  |  |
| `Save the trees (Newick)` and `Save the trees (NEXUS)` | The trees of the sample after the burn-in (and as resampled when read), one tree per line in Newick, or as NEXUS with a note on where they come from. Also in `Export`, Trees of the sample. |  |  | A file with several trees is open |
| `Save style…` | Saves the look of the figure, without its tree or data. |  |  |  |
| `Apply a style…` | Gives a saved look to the current tree. |  |  |  |
| `Reset styles` | Every option back to its default, and no style of its own on any element. The tree (names, branch lengths, rooting, collapsed clades, clade names, fossils), the attached files and the reading properties are kept. |  |  |  |

</details>

<details open class="refgroup">
<summary><strong style="font-size:1.5em">Right-click and canvas</strong></summary>

> A `Right-click` sets one element on its own, or the ones selected, and wins over the left panel. The canvas is where elements are selected, moved and zoomed.

## Right-click menus

`Right-click` any element (on a Mac: `Control-click`) to edit just that element, or everything selected. Values set here win over the panel, and the left panel shows how many elements use their own value. `Shift` + click adds an element to the selection, and `Ctrl` + `Shift` + click (on a Mac: `Cmd` + `Shift` + click) selects a run: the tip names in between, or every branch of the clade of the two branches. Names, branch lengths and clade names can also be edited with a double click. Selected support values, branch values and other node labels can be dragged, and a moved value can stay tied to its node by a line, with its own color, width, style, dot and arrows. Legends, the scale bar, page maps and images can be selected together, moved together and aligned with each other. With several selected, a click on one makes it the reference that the others align to. `Show the branch as cut (—//—)` marks a branch that was shortened by hand, so its length no longer means anything.

| Element&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | What you can change&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|---|---|
| Empty part of the canvas | Tree statistics: tips and nodes, polytomies, rooting, reticulations, branch lengths, ages, fossils and sampled ancestors, tree shape (cherries¹, Colless² and Sackin³ indices, γ⁴), support values and the tree set it comes from |
| Branch | Color, width, line style, branch length label, grafting a fossil, reroot here, extract clade, make a page, copy Newick, delete |
| Clade | Clade color, highlight background (opacity, start, end, gradient, corners, border), collapse, polytomy, copy the tree to a new tab, rotate the children or the whole clade, ladderize, height and fill when collapsed, clade name bar |
| Tip label | Font size, color, style, weight, open nomenclature qualifiers (cf., aff., sp.), extinct tip |
| Node | Dot size, shape, fill, color and border, support label, other node labels, node bars, make a polytomy of its children (and undo it) |
| Grafted fossil | Ages, split the lineage, add fossils to a split, delete |
| Clade name bar | Name, color, sizes, on circular trees, the name along the arc |
| Legend | Title and entry texts, an eye on each entry of legends of categories to leave it out of the legend while the tree keeps it, look of that legend (with the number of decimals of its numbers, when it shows any), overall size, alignment with a selection, hide it |
| Heatmap column title | Its name (also with a double click), and the text size of all the titles. A click selects it |
| Category column | Its colors, shapes and borders, and the text size of all the titles |
| Scale bar | Length, unit, sizes, color, alignment |
| Page box | Rows of the page, look of its tree map, alignment |
| Image | Position, size, opacity, rotation, mirror, layer, alignment |
| Label | Text, size, color, bold, italic, typeface, opacity, rotation, mirror, layer, alignment |
| Density plot | Values and their origin, logarithmic scale, cut below and above, density curve, histogram and its bin width, smoothing, colors (one, or those of the branches or dots), fill, line, and axis |
| LTT plot | Count (cumulative or alive), time bins, background, logarithmic axis, the tree behind, legend, axes and titles. For each line: its name, the whole tree or a clade, fossils included or not, color, width and style |
| Arrow | Color, width, opacity, line style, arrow heads and their size, curvature, space from the anchor at each end, free an anchored end, delete |
| Reticulation | Color, width, arrows and their size, straight or curved line, where it starts and ends along its branches, show its value |
| Value of a reticulation | Text size, color, horizontal and vertical offset |
| Major edge (Full network) | Color, width |
| Value of the major edge | Text size, color, horizontal and vertical offset |
| Any element | Copy style, paste style, reset style |

¹ Cherries: pairs of tips that are each other's closest relatives, hanging from the same node.  
² Colless index (normalized): imbalance, the difference between the tips on each side added over every node, over its largest possible value, so 0 for a balanced tree (with an even number of tips) and 1 for a ladder-like one. Colless is not shifted by its smallest value, so with an odd number of tips even the most balanced tree is above 0. Needs a fully bifurcating tree.  
³ Sackin index (normalized): another measure of imbalance, the number of nodes between each tip and the root added over every tip, set between 0 for a balanced tree and 1 for a ladder-like one. Needs a fully bifurcating tree.  
⁴ γ (gamma) statistic (Pybus & Harvey, 2000): when the branching happened along the tree. Below 0, most branching happened early, near the root, and above 0 late, near the tips. Below −1.645, diversification slowed down significantly over time (one-tailed test at 5%). Only for dated, fully bifurcating trees whose tips all reach the present.

## On the canvas

| Action&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | How&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|---|---|
| Select | Click an element (`Shift-click` to add more) |
| Select mode | Element (single)<br>Clade (`Shift-click` extends the selection to the most recent common ancestor)<br>MRCA (pick two tips) |
| Find tips | Type a name or a pattern with * and ? (`Enter` selects the matches, `Shift+Enter` their clade) |
| Light or dark | Button next to the search box that switches the app between light and dark, whatever the browser uses, and remembers the choice. The canvas stays white |
| Info on hover | Button at the bottom of the panel that shows the tips, branch length and support of the branch under the mouse |
| Move a legend, the scale bar or a page tree map | Hover it and click its lock, then drag it, arrow keys move it 1 px (10 px with `Shift`) |
| Group legends<br>Ungroup | `Ctrl+G` with several legends selected<br>`Ctrl+Shift+G` |
| Zoom and move | Mouse wheel to zoom, drag the empty canvas to move, buttons at the bottom right to fit. With more than 3,000 tips, the figure moves as one picture while the gesture goes on and is drawn sharp when it stops |
| Tabs | Extract clade (`Right-click` menu of a clade) opens the clade in a new tab, with the same style and the supports, ages and frequencies of the full tree. Double-click a tab to rename it. The tab of the full tree cannot be closed |
| Undo<br>Redo | `Ctrl+Z`<br>`Ctrl+Shift+Z` (`Cmd+Shift+Z` on a Mac) |
| Clear the selection | `Esc` |

</details>
