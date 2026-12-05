# Compiled sprites

Status : the toolchain and the drawing runtime are in place and validated
under emulation (August 2026). Survey that preceded the work :
[`sprites-etat-2026-07.md`](../fr/sprites-etat-2026-07.md).

A sprite is not data here, it is **code**. `gfxcomp` turns a PNG into 6809
instructions that write the pixels, and the runtime calls that code. There is
no blitter loop and no mask test at run time : transparency, addresses and
register allocation are all decided at build time.

## The pipeline

```
  PNG  ──gfxcomp──▶  drawing code + erase code + imageset index
                             │
                             ├── one <lwasm> unit, one direntry
                             │
                     load time linker ──▶ addresses and page resolved
                             │
                     the sprite runtime calls the code
```

Declare it in the configuration file :

```xml
<direntry name="assets.sprites" loadtimelink="LINK">
    <lwasm gensource="gen/assets/sprites/sprites.asm">
        <!-- entries.asm brings the file id equates the index needs -->
        <asm filename="gen/directories/disk0/entries.asm"/>
        <gfxcomp gendir="gen/assets/sprites"
                 gensource="gen/assets/sprites/includes.asm"
                 genindex="gen/assets/sprites/index.asm"
                 file="assets.sprites">
            <image name="shell" filename="src/assets/sprites/shell_0.png" index="0">
                <encoder name="bdraw" mirror="none" shift="0"/>
            </image>
            <image name="launcher" filename="src/assets/sprites/launcher.png" index="1">
                <encoder name="bdraw" mirror="none" shift="0"/>
                <encoder name="draw"  mirror="none" shift="0"/>
            </image>
        </gfxcomp>
    </lwasm>
</direntry>
```

`gfxcomp` compiles each `<image>`, writes one source per `<encoder>` into
`gendir`, and returns a `gensource` of INCLUDE lines wrapped in a section —
that is the unit `<lwasm>` assembles. `file` names the direntry the images end
up in : the index needs it to reference their page (see below).

Input PNGs are 8 bit indexed, colour index 0 transparent, 1 to 16 for the
palette.

### Encoders

| name | what it produces | when |
|---|---|---|
| `bdraw` | background backup + draw, plus a matching erase routine | moving sprites |
| `draw` | draw only | overlays, sprites whose background need not survive |
| `bdraw1` | backup + draw, 1bpp planes, plus erase | moving sprites, $26 mode |
| `draw1` | draw only for 1bpp planes | overlays on the $26 two-plane mode |
| `clear1` | draw for 1bpp, clearing erase | moving sprites, sprite-only plane |
| `rle`, `zx0` | compressed image, decompressed to the screen | backgrounds, anything static and large |

The three drawing encoders share one slot in the index. `draw`, `rle` and
`zx0` all answer to the same variant letter, `D`, because the runtime calls
them the same way and the index only ever looks up `B` and `D` — an encoder
with a letter of its own got compiled and then left out of the index entirely.
One image therefore takes at most one of the three, and declaring two is an
error rather than a silent drop.

#### Compressed images are backgrounds, not sprites

`rle` and `zx0` are not simply "smaller sprites". The encoder **discards
transparency** — every pixel gets a colour, index 0 included — and emits one
contiguous run of the plane buffer rather than per-line fragments. The
decompressor writes that run straight to the screen with `stb ,u+`, so it
covers **every byte of every line the image spans**, at the full 40 bytes per
plane, whatever the image's own width.

Declare them full width. A narrow compressed image assembles, links and draws
without complaining, and quietly wipes the whole lines it sits on.

That property is read from the encoder, not from a screenshot. An earlier
version of this note leaned on how a narrow band *looked* on screen, and that
evidence was worthless: the bench was not switching the machine into 160x200
16 colours, so everything it drew was being read back as the boot mode,
320x200 with two colours per 8 horizontal pixels. A game mode that draws has
to call `_gfxmode.setBM16`.

The macros write the gate array (`$E7DC`) only, the monitor never learns
the mode. On TO8 the boot sector sets the monitor's `SCRMOD` (`$605F`) to
`$40` before it reads the loader, and leaves the warm-reset signature
(`$60FE-FF` = `$A55A`) alone, so that a reset keeps `SCRMOD`, reprograms the
gate array and brings the menu back in 40 columns. Bits 7 and 2 stay clear, so the
monitor's `PUTC` still writes as in 40 columns (the loader's disk prompt and
I/O error). See [migration/reset-to-40-columns.md](migration/reset-to-40-columns.md).

A compressed image also has no erase routine, so the object carrying it must
set `render_overlay_mask`. That flag does both halves of the job: it sends
`CheckSpritesRefresh` to the `D` slot, the only one a compressed image is
filed under, and it tells `EraseSprites` there is nothing to call. Its
imageset entry is three bytes rather than seven for the same reason — the
erase fields are simply absent, and nothing reads them.

To draw one, the game mode has to include the decompressor before the sprite
pack, which ends on `ifndef` stubs for the extended encoders :

```asm
        INCLUDE "engine/graphics/codec/zx0_mega.asm"
        INCLUDE "engine/graphics/sprite/sprite-background-erase-ext-pack.asm"
```

A game with no compressed image leaves that line out and pays nothing.

`mirror` is `none`, `x`, `y` or `xy` ; `shift` pre-shifts the image by whole
pixels so odd positions cost nothing at run time — the runtime picks between
the plain and the pre-shifted variant on the parity of the position, so both
are usually compiled together. Each combination is a
**variant**, named `<mirror><encoder><shift>` — `NB0` is unmirrored bdraw
unshifted. That name, v1's, is what the generated symbols carry :
`adr_shell_NB0`, `adr_shell_NB0_erase`.

#### 1bpp sprites for the $26 two-plane mode

`bdraw1`, `draw1` and `clear1` compile the same PNGs for a 320x200 1bpp plane
instead of the BM16 nibble planes. Input PNGs stay 8 bit indexed, but only
colour index 0 (transparent) and 1 (ink) are accepted — a plane shows a
single colour, so a wider palette would be a lie.

Three deliberate restrictions, all checked at build time with an explicit
error rather than silent miscompilation :

- only `shift="0"` : 1bpp sprites are byte-aligned, the game draws them at x
  positions that are multiples of 8 (one screen byte is 8 pixels, bit 7
  first) ;
- `planes` must stay `pointer` : the generated code is plane-agnostic, the
  plane is selected at run time by the screen address the caller passes in U ;
- images wider than 320 pixels are refused.

The variants keep the `NB0` / `ND0` names, so the imageset index layout is
unchanged and no game configuration has to learn a new addressing scheme
(`clear1` answers to `B` like `bdraw1`, and the two must not mix on one
image). The matching 1bpp runtime (plane selection, `x/8` addressing) is a
separate phase — 1bpp code drawn by the BM16 runtime would land at the wrong
addresses.

`clear1` is for planes that hold sprites only : the background is empty by
design, so its erase routine clears the drawn bytes (`CLR`) instead of
restoring a backup, and no background cell is ever allocated. The game
selects it at build time with `CLEAR1BPP equ 1` before including the sprite
pack ; backup (`bdraw1`) and clear sprites cannot mix in one build.

#### 320x200 in 4 colours : `videomode="bm4s"`

The TO8 bitmap 4 "special" mode (`$41`, TO8 / TO8D / TO9+ only, set by
`_gfxmode.setBM4S`) has the byte layout of BM16 with 2 bit pixels : a byte
holds four pixels, leftmost in bits 7-6, and the RAMA byte of an address
shows the four pixels to the left of its RAMB byte. A BM16 pixel therefore
covers two `$41` pixels, the pair (left, right) being the BM16 colour
`(left << 2) | right`.

`<gfxcomp videomode="bm4s">` reads its PNGs drawn as they show : 320
pixels wide at most, in 4 colours (indexes 1 to 4 for the palette entries 0
to 3, 0 transparent). It packs them by pixel pairs into the BM16 pictures
the encoders draw, and from there nothing changes — the encoders, the
imageset index, the sprite runtime, the pre-shifts. `<png2pal>` reads the
palette from the same PNGs. The default, `videomode="bm16"`, is the
encoders' own model ; the name and its values are png2bin's, which calls
the same layout `bm4s` (or `t1s`).

What the game sees :

- a position unit is two screen pixels : `x_pixel` keeps its 0..159 range,
  and a pre-shifted variant (`shift="1"`) is a 2 pixel shift ;
- transparency goes by pixel pairs for every encoder but one : a pair is
  transparent as a whole or not at all, and a half transparent pair is a
  build error naming it, as are an odd width and a fifth colour ;
- the exception is `draw` without mirror nor half lines : a byte holding a
  half transparent pair (one pixel opaque, the other not) is laid once for
  its four pixels, before the plane's pattern code : `LDA n,U / ANDA #mask /
  ORA #colours / STA n,U`, the AND left out when the colours set every
  opaque bit, the OR when they are all 0, two neighbour bytes through D. The
  byte's other pair, when whole, joins that write and leaves the pattern
  code, so no byte is read and written twice. U walks between the writes
  (LEAU placed by dynamic programming so that each offset is none, 5 or 8
  bits, bytes first then cycles), and the walk is folded into the pattern
  code's first LEAU. A byte costs 6 to 10 bytes and 8 to 14 cycles ; a
  picture without half pairs compiles as before ;
- the 1bpp encoders have no bm4s form and are refused.

`examples/bm4s` is the bench (`ci/toje-bench/bm4s_ut.py` compares the screen
against the 320 pixel sources).

## The imageset index

The index is the table the runtime reads to find out what to draw. Its layout
comes from v1 unchanged :

```
idx_<name>              equ <index>     ; the id, also emitted as a byte
set_<name>
        fcb  n, x, y, xy               ; offset of each mirror's sub set
        fcb  x_size, y_size            ; drawn area, transparent border trimmed
        fcb  center_offset             ; width correction, see below
        ; then, per sub set, for each variant it holds :
        fcb  page                      ; cartridge window register value
        fdb  adr_<name>_<variant>      ; the drawing code
        fcb  page
        fdb  adr_<name>_<variant>_erase
        fcb  nb_cell                   ; background cells the erase needs
```

A mirror with no variant of its own falls back to one that exists, so the four
offsets are never zero once a single variant is compiled.

`center_offset` is a correction derived from the image width, `-1` through `3`
by `width % 8`. The runtime reads it twice — `CheckSpritesRefresh` xors it with
`x_pixel` to choose between the unshifted and the 1 pixel shifted variant, and
`DrawSprites` subtracts it before turning the position into a screen address —
so one off puts the sprite a pixel away, or selects a variant that was never
compiled and the sprite vanishes. The bench compares it against v1 for that
reason.

**The page is a reference the builder resolves.** v1 placed pages during a
global build pass and wrote the number in. v2 writes the reference
symbolically — the generated source reads `assets.sprites$PAGE+$60`, the
`+$60` carrying the RAM over cartridge bits since the byte goes straight to
the cartridge window register — and the placement service turns it into a
number. In a file with an attributed place and `bake="auto"` (the corpus
state) the byte is baked at build time and the index costs no link data ; in
a file left load-time linked it survives as an `externPg` relocation the
loader resolves when the file is loaded. Both forms consume the same service
the spread form below uses : `<imageset>` asks it per image, this in-unit
form asks it once for the whole set.

The unit must include the directory's `entries.asm` : that is where the file
id equate an `externPg` relocation resolves against is defined — the baked
form does not read it, but one source serves both modes.

Exported for the rest of the game to link against : `set_<name>`,
`idx_<name>`, and every `adr_<name>_<variant>` (but a shared variant's, below).

### Shared variants : `share="identical"`

A variant drawing exactly the same pixels with the same encoder as one compiled
before need not be compiled again : an image symmetric about its axis is its
own mirror, and an image is often the mirror of another (a ball opening to
the left and the same ball opening to the right). With `share="identical"` on
the `<gfxcomp>`, such a variant compiles nothing : its index entry points at
the first variant's routine — the same code, the same page.

```xml
<gfxcomp imageset="ball" share="identical" gendir="..." gensource="...">
```

- The test is the variant's content after mirror and shift (its pixels, the
  encoder, the shift, the position, the planes, the alpha, the size and the
  video memory model) : what decides the emitted code, the name left out.
- Variants are shared within the set — every slice of a spread set (each
  `<gfxcomp imageset=...>`), or this file with `genindex` — never between
  sets : a set's images are loaded together, so the routine an entry points
  at is there when it is drawn.
- A shared variant has **no** `adr_<name>_<variant>` of its own : code that
  calls a drawing routine by name, outside the index, keeps `share="none"`
  (the default, every variant compiled as before) for that set. The build
  says so — an undefined `adr_` symbol.
- The 1bpp encoders keep their own routines.

Measured on Sonic 2's Oil Ocean : the launch ball's 8 frames in their 4
mirrors are 14 distinct drawings, 32 compiled before (21.6 KB to 10.5 KB).

### Two ways to reach the second plane

A drawing routine touches both video planes, and how it gets to the second one
is the **caller's** business, not the image's :

```xml
<encoder name="draw" mirror="none" shift="0" planes="offset"/>
```

| `planes` | second plane | U on exit |
|---|---|---|
| `pointer` *(default)* | `glb_screen_location_1` | consumed |
| `offset` | `U − planedistance` | **given back** |
| `cursor` | the caller's cursor, in `Y` | consumed ; **Y left on the next cell** |

The default suits a sprite drawn once at a computed position. `offset` suits a
caller drawing a **row** of them — a HUD advancing U by one byte between digits
— which cannot afford to reload the plane pointer at every sprite. Each
plane's code walks U to reach its writes (`LEAU`, `PSHU`) and stops where its
walk ends : the `LEAU` to the second plane takes the first plane's walk back
with the plane distance (folded into the second plane's first `LEAU` when its
code starts with one), and the `LEAU` out takes the second plane's walk back.
Before 02/11/2026 both moved by the plane distance alone, right only for a
sprite whose code never moves U (R-Type's 7 line digits) : a 16 line HUD head
with a transparent top line drew its second plane 4 lines and a byte off.
`offset` applies to the `draw` encoder only : `bdraw` restores a background
through its own cells and the compressed encoders stream, so neither addresses
the planes this way, and asking for it there is an error rather than a silent
no-op. Any other move of U in the code (`LDU`, auto increment) is refused at
compile time rather than given back wrong.

`cursor` is a tile loop's : the loop walks a row of cells with Y on the first
plane and points U at the second, the routine draws the second plane through
Y and ends with Y one cell further (the image's width in plane bytes, 2 for
an 8 pixel tile) — the loop neither stores its cursor for the routine nor
advances it after the call (`TilemapBuffer.PLANES_CURSOR`). The caller's X and Y
are live : a routine whose code would use either is refused at build time.

`planedistance` is a `<gfxcomp>` attribute, 8192 by default : the distance
between the two halves of the TO8 video window. A machine constant, not a
property of the image, and not derivable from the geometry above — so it is
declared.

This is what let R-Type's HUD stop carrying its twelve digits as pasted
assembly ; see
[migration/pasted-generated-code.md](migration/pasted-generated-code.md).

### When the code outgrows a page

One relocation for the whole set holds only while every image is compiled into
the same file. A big set is not : R-Type's explosion is thirteen sprites, five
of them 24x48, for 17 881 bytes — more than a page.

The code is then split over ordinary arena files — the packer places each
whole if it fits and cuts between images if it cannot — while the **index
stays in one page** : `CheckSpritesRefresh` mounts `Img_Page_Index[id]`
before dereferencing `image_set,u`, so the descriptors cannot be spread.
Compiling and indexing become two elements.

```xml
<file name="common.explosion.imgSmall" linkdata="LINK" arena="objects">
    <lwasm gensource="gen/fx/explosion-imgsmall.asm">
        <gfxcomp gendir="gen/fx/explosion"
                 gensource="gen/fx/explosion/includesSmall.asm"
                 imageset="explosion">      <!-- names the geometry it measures -->
            <image name="expSmall_0" filename="…/blast_small_0.png" index="0">
                <encoder name="bdraw" mirror="none" shift="0"/>
            </image>
            …
        </gfxcomp>
    </lwasm>
</file>

<file name="common.explosion" linkdata="LINK" arena="objects">
    <lwasm gensource="gen/fx/explosion.asm">
        <asm filename="src/common/fx/explosion/explosion.asm"/>
        <imageset name="explosion" gensource="gen/fx/explosion/index.asm"/>
    </lwasm>
</file>
```

`<imageset>` writes the same table, with two differences : the page is **asked
per image** and baked as a literal — two frames of one animation legitimately
sit on different pages — and the drawing routines are imports, this unit no
longer holding them. Its section defaults to `code.static`, so the addresses
are baked too and the set costs no link data at all.

The images must be declared **before** the index, for the same reason a
`<tilemap>` comes after its tileset : the page of a symbol is known once the
file holding it is placed. The scene loads both by name.

This is the shape v1's index had all along — a page byte per frame, its builder
having placed the pages itself. See
[migration/imageset-pages.md](migration/imageset-pages.md).

## Drawing

The runtime is v1's, imported as is. A frame looks like this — the order is
the contract, not a suggestion ; the section between `_gfxlock.on` and
`_gfxlock.off` is the loop's only one, every write to the screen inside it
([`gfxlock.md`](gfxlock.md)) :

```asm
        jsr   RunObjects              ; each object updates itself and calls
                                      ; DisplaySprite to register in the
                                      ; priority structure of the buffer
        jsr   CheckSpritesRefresh     ; per object : mirror, mapping frame,
                                      ; screen bounds, erase and draw decisions
        _gfxlock.on
        jsr   EraseSprites            ; restore the backgrounds, free the cells
        jsr   UnsetDisplayPriority    ; apply priority changes
        ; anything that must end up inside a background backup goes here
        jsr   DrawSprites             ; allocate cells, mount the page, draw
        ; anything that must not be captured goes here (HUD, starfield)
        _gfxlock.off
        _gfxlock.loop
```

`InitDrawSprites` runs once at start up : it sets the camera offsets, and
nothing draws without it.

`DisplaySprite` runs **every frame**, from the object's own routine. It
registers the object in the priority structure of the buffer being drawn, and
there is one structure per buffer.

### Animation

`AnimateSprite` walks a table of a frame duration, one imageset address per
frame, and an end marker. `<animation>` generates it, next to the images it
points at :

```xml
<animation name="Ani_shell" duration="8">
    <frame image="shell"/>
    <frame image="launcher"/>
</animation>
```

Frames name **images**, not symbols : the element writes `set_<image>` itself,
so a game mode never spells out the generated naming. `end` picks the marker —
`reset` (the default, start over), `goback` with `frames`, `goto` with
`animation`, or `nextroutine` / `resetandsubroutine` / `nextsubroutine`, which
hand control back to the object. The values are written out rather than the
equates of `constants-animation.equ`, so the table assembles in whatever unit
it lands in.

Put it in the same `<lwasm>` unit as the `<gfxcomp>` whose images it uses, and
point `Ani_Page_Index` at **that** direntry's region — the index has to follow
wherever the build placed the table, which is not necessarily the game mode.

`anim,u` points straight at the label when it is positive. A negative value is
a signed offset into `Ani_Asd_Index`, a per object table of animations, which
lets an object switch animation by index rather than by address.

### What a game mode has to provide

The engine sizes nothing by itself. A game mode declares :

- `nb_graphical_objects`, `nb_dynamic_objects`, `ext_variables_size` — they
  size the object tables and the priority structure ;
- the object status tables themselves, at fixed addresses. In a v2 game mode
  these are **equates**, not `fill` directives : the direntry is relocatable
  and its first byte is the entry point, so nothing but code belongs there ;
- `Img_Page_Index`, `Obj_Index_Page`, `Obj_Index_Address`, and `Ani_Page_Index`
  with `Ani_Asd_Index` once it animates — per object id, the page holding its
  imageset, the page and entry point of its code, and the page of its
  animation table. v1
  generated these during its placement pass ; v2 has no object pipeline yet,
  so a game mode writes them by hand for now. They hold **register values**,
  cartridge window bits included (`map.RAM_OVER_CART+<region>.page`).

`examples/sprites` is the smallest complete case : two PNGs, one object, the
frame order above, and assertions at `$9C00`.

### Palette

The runtime reads the palette through a **pointer**, `Pal_current`, so nothing
is copied — installing one is three instructions, v1's:

```asm
        ldd   #Pal_sprites
        std   Pal_current
        clr   PalRefresh          ; $FF nothing to do, 0 push it
```

`Pal_buffer` is not on that path: it is the scratch the fade object
interpolates into, and it repoints `Pal_current` at itself while it works.

`<png2pal>` produces the table two ways, and they coexist because
`Pal_current` is only a pointer:

```xml
<!-- inside a <lwasm> unit : a linkable table, its label exported -->
<png2pal symbol="Pal_sprites" filename="src/assets/sprites/shell_0.png"/>

<!-- as direntry content : 32 loadable bytes, swappable per region -->
<direntry name="assets.palettes.level1">
    <png2pal mode="bin" filename="src/assets/level1/palette.png"/>
</direntry>
```

`offset` defaults to 1 and that matters : colour 0 of a PNG is the transparent
index, the drawing code stores `pixel - 1`, so palette entry 1 becomes hardware
colour 0 and the chain lines up.

**A palette reached through `Pal_current` has to sit in memory that is always
addressable.** `PalUpdateNow` runs under interrupt, and it will read the
pointer whatever page happens to be mounted — so generate it into the game
mode's unit, or copy it into `Pal_buffer` while its page is up.

### Positions

`x_pixel` / `y_pixel` are screen coordinates in a **shifted frame** :
`screen_left`..`screen_right` by `screen_top`..`screen_bottom`, that is
48..207 by 28..227. The margin lets a position just off screen stay inside a
byte. A sprite whose bounding box leaves that frame is flagged out of range
and silently not drawn — the first thing to check when nothing appears.

Setting `render_playfieldcoord` in `render_flags` switches the object to
playfield coordinates (`x_pos` / `y_pos`), which the engine converts through
the camera offsets. Without that flag `x_pos` is never read.

The position names one pixel of the image, its anchor, chosen per encoder
by `position`. `center` (the default, v1's) is column `(w-1)/2`, row
`(h-1)/2` ; `center-w2` is `w/2`, `h/2`, the origin of art converted from
the Mega Drive (an even image's middle, a mirror taking dx to -1-dx). The
two differ on an even size only, by one pixel and one row : a game whose
positions come from the original's code takes `center-w2`, and its
positions need no correction.

A game that draws its screen on every other line (Sonic 2's half-line
Emerald Hill) compiles its sprites with `halfline="true"` : only the rows at
an even distance from the anchor row are kept, after the mirror, and the
others become transparent. The engine define `BuildSprites.HALFLINE` rounds
the screen row down to even in the playfield and `xy_pixel` paths, so the
anchor row, hence every drawn row, falls on an even line. The
background-erase mode has the same define, `DrawSprites.HALFLINE` : its
`DRS_XYToAddress` rounds the row down to even (Sonic 2's half-line special
stage, whose sprites and object layers all go through it).

`BuildSprites.EVEN_X` floors a playfield sprite's x (and a multi-sprite's
children's) to an even pixel before anything else, for a game whose camera
moves by even steps (its tilemap drawn by 2 pixels) and whose sprites have
no shifted variant. Without it, an odd x - camera falls back to the
unshifted image rounded by the image's centre parity, which can be the
other way than the camera's rounding : a sprite the camera follows, 1 pixel
from it one loop in two, is drawn 2 pixels apart (Sonic 2's main character
shaking as he runs). Cost : 2 bytes and 2 cycles a sprite.

`BuildSprites.YWRAP` lets the playfield wrap vertically, 2048 lines high (Sonic
2's Metropolis, whose acts join their bottom to their top) : while
`BuildSprites.yWrapMask` holds `$07` (the game sets it, the default `$FF`
wraps nothing), a playfield sprite's line is its distance to the camera's
taken round the 2048 lines, signed, so a sprite just past the playfield's
bottom shows above its top and the other way round. The playfield's
positions and the camera's stay within 0-2047 (the game's own wrap). The
tilemap needs nothing of it : the map's layout carries its first rows again
after its last (the rows the view reads down from a camera near the
bottom), and a camera crossing the wrap moves past a view, so the buffer
redraws the whole view. Cost : 13 bytes, and 12 cycles a playfield sprite.

### Backgrounds

A `bdraw` sprite saves what it covers before drawing, into cells allocated by
`BgBufferAlloc` (`nb_cell` of them, from the index). `EraseSprites` replays
the save in reverse and releases the cells. Allocation and release balance out
over a frame : the bench watches the head of the free cell list, which is what
a leak would move.

The cells fill the video half page `$4000-$5FFF` down from `cell_start_adr`
(`$6000`) : `nb_free_cells` cells of 64 bytes, 128 by default, the whole half
page. A game that keeps part of the half page for something else (a sprite
stream manager, [spritestream](spritestream.md)) declares fewer before including
the pack, `nb_free_cells equ 24` : the cells then take `$5A00-$5FFF`, the rest
is its own. Both are `IFNDEF` : a game that declares neither is unchanged.

An overlay sprite — a `draw` or compressed image — skips all of that. It is
never backed up and never erased, so it stays on screen until something else
paints over it. Note that `rsv_bgdata` is **not** a way to tell the two apart:
`DrawSprites` stores whatever the draw routine left in U there for every
sprite. The bit that decides is `rsv_prev_render_overlay_mask`, which is what
`EraseSprites` itself reads.

## Two spaces, two kinds of transform

An image goes through **mirror, then planing, then pre-shift**, and the order
is not a preference : the three steps do not live in the same space.

The mirror is a source transform — pixels in, pixels out — and the planing that
follows measures everything from its result. The pre-shift is a screen
transform : the two planes hold the even and the odd pixels of a line, so
moving the image across by one pixel means walking data out of one plane into
the other with a carry into the next byte, and wrapping what leaves the line.
It has no meaning on the source image.

The code says so. `ImageTransform` and `PlaneTransform` are separate
interfaces, typed by what they act on, so a screen transform cannot be applied
to a BufferedImage — it does not compile. They were one interface once, typed
over BufferedImage, and the pre-shift was written as a translate on the source
because nothing said it could not be.

The order also carries an invariant the imageset depends on: **a shifted
variant declares the geometry of the unshifted one**. The index keeps a single
x1/y1 per mirror group, shared by every variant in it, and lets the shifted one
write them — so a shift that moved the bounding box would corrupt the group.
Measuring during the planing, before the shift, makes that true by
construction rather than by care. A test pins it.

## Reproducible builds

Past a node size the search that orders instruction groups is random. Left
unseeded it made the same PNG give 542 bytes on one run and 544 on the next.
Both generators now seed it with the same fixed constant, so a sprite's code
depends on its pixels alone : not on the machine, not on the image's name, not
on where it sits in the build, not on the run.

That is a requirement, not a convenience. Region destinations are placed by
hand, against budgets someone computed once ; a size that drifts between
builds would eat into one of them silently. It is also what keeps the byte for
byte image comparison usable as this repository's validation method now that
generated sprite code is part of the corpus.

The `maxTries` knob v1 exposes does not substitute for this. It sets the node
size below which the search is exhaustive, capped by a factorial table that
stops at 9!, so raising it past 362880 changes nothing — measured, 100 million
tries still gives 542 against 541 bytes on two runs. Setting it to 0 does not
help either : v1's `draw` loop would indeed stop swapping, but its `bdraw` loop
was later changed to keep going "until a solution is found", which makes the
first swap unconditional.

## Parity with v1

The port is checked against the original generator, not against itself :
`toolbox/graphics/gfxcomp/bench/run.sh` runs the same PNG through both chains,
assembles both with the same lwasm and compares.

The two generators emit **byte identical** code on every case of the bench,
including the sprites large enough to reach the random branch — that is what
seeding both sides with the same constant buys. The bench still measures
whether v1 reproduces itself rather than assuming it, and falls back to
comparing sizes within 1% if it does not : that path is now a regression
detector for the seeding, not the normal outcome.

`checkindex.py` extends the comparison to the index : geometry must match the
v1 encoders exactly, and the cell count must follow the one deviation that is
deliberate — the erase margin is 12 bytes where v1 used 16, because the v2
interrupt manager switches S to its own buffer in its first instruction, so
only the hardware push reaches the user stack.

That check earned its place on its first run, catching a one pixel error in
the horizontal centring that had been in the port from the start.

## The decompressor no longer cares where it lands

`zx0_6809_mega.asm` used to pad itself onto a 256 byte boundary — up to 255
wasted bytes — so that a handful of self modified bytes would share one page
and could be reached through the direct page in two bytes each. That padding
is meaningless in a relocatable object: `*` is relative to the section, and
the page it names is not the page the code ends up in. It is the single reason
compiled sprites could never use a compressed image.

Deriving DP from the program counter at run time does work, but it only moves
the problem: the bytes must still share a page, and nothing in a relocatable
unit can promise that. The v2 decompressor reaches them **extended** instead,
which removes the constraint rather than checking it. Twelve accesses, so
twelve bytes and about 6% of decompression time, and `bsr zx0_reload` had to
become `lbsr` once the routine grew.

The two length registers moved out of the code and into the direct page, named
by `ZX0_DP` at the include site — see [direct-page.md](direct-page.md), which
also explains why the routine sets DP itself rather than inheriting it.
`zx0_offset` is the exception: it computes `Y = U + offset16`, which needs D,
and A carries the bit stream, so it stays self modified with extended writes —
extended reaches any address, so it constrains nothing either.

That price lands where it is cheapest. The two callers are the bootloader,
which decompresses while a scene loads and is in no hurry, and compiled sprite
drawing, which is relocatable and so never had the fast path to lose. What it
buys is that neither can be broken by where it was placed — including the
bootloader, whose own copy satisfied the constraint by luck and was checked by
nothing.
