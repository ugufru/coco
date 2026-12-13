# Getting Started — Illustration Image Prompts

Each entry shows the target filename, the illustration type (for sizing reference),
and the prompt text from the HTML placeholder.

To add a finished image, replace the placeholder div with the pattern from Chapter 9:
```html
<div class="illustration illustration-TYPE" style="padding:0;border:none;background:none;">
  <img src="images/FILENAME" alt="DESCRIPTION" style="width:100%;height:auto;display:block;">
</div>
```
For openers use `height:100%; object-fit:cover` instead of `height:auto`.

---

## Cover (tutorial.html)

| File | Type | Done |
|------|------|------|
| `cover-1.png` | cover (340×200px) | ✅ |

CoCo character in a lab coat, holding a soldering iron in one hand and a Forth source
listing in the other. Behind it: a real Color Computer on a workbench, screen glowing
green with text. Workbench has a microSD card, a serial cable, and scattered assembly
listings. Friendly, confident expression. Rainbow stripe along the bottom edge of the
scene.

---

## Chapter 0: About Forth

| File | Type | Done |
|------|------|------|
| `chapter0-1.png` | opener | ✅ |

**chapter0-1** (opener)
CoCo character in an astronomer's coat, standing at a large vintage radio telescope
dish, clipboard in hand, night sky behind. Small Forth code snippets float in the air
around the dish.

---

## Chapter 1 — Meet Your Stack

| File | Type | Done |
|------|------|------|
| `chapter1-1.png` | opener | ✅ |
| `chapter1-2.png` | aside | ✅ |
| `chapter1-3.png` | small | ✅ |
| `chapter1-4.png` | bug (54×54px icon) | ✅ |
| `chapter1-5.png` | aside | ✅ |
| `chapter1-6.png` | bug (54×54px icon) | ✅ |
| `chapter1-7.png` | small | ✅ |

**chapter1-1** (opener)
CoCo character standing proudly next to a tall tower of numbered blocks (65, 1, 42…),
arms raised, big grin. One block has just been placed on top.

**chapter1-2** (aside)
A spring-loaded cafeteria plate dispenser. Top plate is labeled with a big "65". A
downward arrow labeled "PUSH" and an upward arrow labeled "POP" flank the stack.

**chapter1-3** (small)
CoCo character pointing at a glowing letter "A" on a tiny green screen. Pleased
expression. Number "65" floats nearby with a small arrow toward the screen.

**chapter1-4** (bug icon)
Cartoon beetle, alarmed expression.

**chapter1-5** (aside)
CoCo character beside a transparent column showing numbered boxes stacking and
unstacking. Expression: concentrating, one finger raised as if counting.

**chapter1-6** (bug icon)
Cartoon beetle, dizzy expression, stars circling head.

**chapter1-7** (small)
CoCo character sitting at a desk with pencil in hand, blank screen in front of it,
looking ready and eager.

---

## Chapter 2 — Say Something

| File | Type | Done |
|------|------|------|
| `chapter2-1.png` | opener | ✅ |
| `chapter2-2.png` | aside | ✅ |
| `chapter2-3.png` | aside | ✅ |
| `chapter2-4.png` | small | ✅ |

**chapter2-1** (opener)
CoCo character at an old manual typewriter, yanking the carriage return lever with a
satisfying CLUNK. Bright "CR" floats in the air in chunky letters. Stack of typed pages
beside the typewriter, each one showing a complete line of text. Cheerful, purposeful
expression.

**chapter2-2** (aside)
A factory conveyor belt. Each station (a little CoCo robot) does one job — one prints
a letter, the next prints another, the last one pulls a big CR lever. The finished
product rolls off the end of the belt: a complete line of text.

**chapter2-3** (aside)
CoCo character standing back, arms crossed, admiring the screen. Screen shows
"BARE NAKED FORTH" on one line and "----------------" beneath it. Expression:
satisfied, like an artist stepping back from a finished painting.

**chapter2-4** (small)
CoCo character rolling up sleeves, determined expression, green screen glowing in the
background waiting for input.

---

## Chapter 3 — Make Your Own Words

| File | Type | Done |
|------|------|------|
| `chapter3-1.png` | opener | ✅ |
| `chapter3-2.png` | aside | ✅ |
| `chapter3-3.png` | aside | ✅ |
| `chapter3-4.png` | small | ✅ |

**chapter3-1** (opener)
CoCo character holding a big stamp labeled "LETTER" and pressing it onto a grid of
blank squares. Each square it stamps fills in with a letter. A stack of different stamps
sits nearby: "BARE", "NAKED", "FORTH", "TITLE". Enthusiastic expression, ink on its fingers.

**chapter3-2** (aside)
A ruler laid across the alphabet — A at one end, Z at the other. A bracket shows the
distance from A to O is 14. CoCo character reading the ruler, pencil in hand.

**chapter3-3** (aside)
A pyramid of boxes. Bottom row: LETTER, SP. Middle row: BARE, NAKED, FORTH. Top: TITLE.
Arrows point upward showing each level built on the one below. CoCo character standing
beside it, arms crossed, looking satisfied.

**chapter3-4** (small)
CoCo character at a chalkboard with the alphabet written out, pointing at various
letters and writing offset numbers beneath them. Chalk dust in the air. Pleased
expression.

---

## Chapter 4 — The Stack Is Your Friend

| File | Type | Done |
|------|------|------|
| `chapter4-1.png` | opener | ✅ |
| `chapter4-2.png` | aside | ✅ |
| `chapter4-3.png` | aside | ✅ |
| `chapter4-4.png` | small | ✅ |

**chapter4-1** (opener)
CoCo character as a juggler, keeping four numbered plates in the air labeled DUP, DROP,
SWAP, OVER. Each plate has a little arrow diagram showing what it does to a stack. The
character looks relaxed and confident — clearly in control. Stack of plates nearby on
a table.

**chapter4-2** (aside)
A photocopier with a single plate going in and two identical plates coming out. Label:
DUP. Stack diagram below: [7] becomes [7 7].

**chapter4-3** (aside)
Two plates on a table with hands crossed over them, about to swap positions. Left plate
labeled "n1", right labeled "n2". Arrows show n2 going where n1 was and vice versa.

**chapter4-4** (small)
CoCo character standing next to a whiteboard with stack diagrams drawn on it — boxes
with arrows showing DUP, DROP, SWAP, OVER. Marker in hand, explaining to an imaginary
student.

---

## Chapter 5 — Remember Things

| File | Type | Done |
|------|------|------|
| `chapter5-1.png` | opener | ✅ |
| `chapter5-2.png` | aside | ✅ |
| `chapter5-3.png` | small | ✅ |

**chapter5-1** (opener)
CoCo character sticking a Post-it note labeled "BASE = 7" onto a bulletin board. A
stack of plates sits on a nearby table — but instead of adding more plates, the
character is writing the top plate's number on the note and then removing the plate.
Another note on the board already reads "SCORE = 0". Bulletin board is covered with
neat sticky notes. Organized expression.

**chapter5-2** (aside)
A small mailbox labeled "BASE" with a number card "7" visible inside through a window.
CoCo character reaching in to read the card. Two arrows: one pointing in (store), one
pointing out (fetch).

**chapter5-3** (small)
CoCo character writing offset numbers on a row of small mailboxes labeled BASE, SCORE,
COUNT. Pencil in hand, squinting thoughtfully at the row. Small numbers visible in each
slot.

---

## Chapter 6 — Count and Loop

| File | Type | Done |
|------|------|------|
| `chapter6-1.png` | opener | ✅ |
| `chapter6-2.png` | aside | ✅ |
| `chapter6-3.png` | small | ✅ |

**chapter6-1** (opener)
CoCo character standing in front of a chalkboard with the letters A through Z written
in a single row. Character is holding a piece of chalk with a satisfied expression,
having just finished the alphabet in one smooth motion. A looping arrow drawn below
the letters implies the process ran on its own. Counter labeled "26" sits on the corner
of the board.

**chapter6-2** (aside)
A conveyor belt with numbered bins 0 through 4. A robotic arm above it performs the
same action on each bin as it passes. A counter on the side advances each cycle. The
belt wraps around — when it reaches the limit, it stops.

**chapter6-3** (small)
CoCo character kneeling beside a large gear labeled "LOOP", adjusting its teeth with a
wrench. The gear meshes with a smaller gear labeled "I". Output letters spill out from
the far side like a ticker tape.

---

## Chapter 7 — Decisions

| File | Type | Done |
|------|------|------|
| `chapter7-1.png` | opener | ✅ |
| `chapter7-2.png` | aside | ✅ |
| `chapter7-3.png` | small | ✅ |

**chapter7-1** (opener)
CoCo character standing at a fork in the road. One path is labeled PASS and leads
uphill into sunshine; the other is labeled FAIL and leads downward into shadow. The
character holds a sign reading "50?" and looks thoughtful, as if weighing the score
against the threshold. A small stack of numbers is visible beside the character.

**chapter7-2** (aside)
Two numbered blocks sitting on a balance scale. The left block reads "n1", the right
reads "n2". A flag — a small triangular banner — hangs from the fulcrum. When n1 is
lighter (smaller) the flag reads TRUE; otherwise FALSE. Simple, schematic, no
decoration.

**chapter7-3** (small)
CoCo character holding a stack of numbered cards, sorting them into two piles: one
labeled Y, the other N. A large question mark floats above as if waiting for the
decision.

---

## Chapter 8 — Read the Keyboard

| File | Type | Done |
|------|------|------|
| `chapter8-1.png` | opener | ✅ |
| `chapter8-2.png` | aside | ✅ |
| `chapter8-3.png` | small | ✅ |

**chapter8-1** (opener)
CoCo character sitting at the keyboard with one finger hovering over the Y key. The
screen shows a blinking cursor and the word "SURE?" printed above it. The character's
expression is expectant — waiting. A small speech bubble from the screen reads "...".
Simple, clean, slightly tense.

**chapter8-2** (aside)
A large key-shaped button hovering above the data stack. When pressed, it drops a
number (the character code) onto the top of the stack. The number is labeled with both
the key symbol (Y) and its ASCII value (89). Minimal, iconic.

**chapter8-3** (small)
CoCo character holding a large ear trumpet aimed at the keyboard, listening carefully
for the next keypress. A single key floats above the keyboard with a question mark on
it.

---

## Chapter 9 — Numbers on Screen

| File | Type | Done |
|------|------|------|
| `chapter9-1.jpg` | opener | ✅ |
| `chapter9-2.jpg` | aside | ✅ |
| `chapter9-3.jpg` | small | ✅ |

**chapter9-1** (opener)
CoCo character standing beside a chalkboard showing the equation "6 × 7 = ?" with a
large question mark where the answer should be. The character is holding a piece of
chalk and looking at the stack (drawn as a column of blocks) where the number 42 is
clearly visible on top. The character looks puzzled: the answer is right there on the
stack, but the screen is empty.

**chapter9-2** (aside)
A pie cut into slices. "17 slices, 5 people: each gets 3, with 2 left over." The
quotient (3) and remainder (2) sit on the stack as two separate values. Remainder is
below, quotient is on top.

**chapter9-3** (small)
CoCo character holding a large digit card showing "42", triumphant expression, with
smaller digit cards for "4" and "2" floating nearby. A stack diagram in the background
shows the recursive calls neatly stacked.

---

## Chapter 10 — The Calculator

| File | Type | Done |
|------|------|------|
| `chapter10-1.png` | opener | ✅ |
| `chapter10-2.png` | aside | ✅ |
| `chapter10-3.png` | small | ✅ |

**chapter10-1** (opener)
CoCo character standing beside a large hand-held calculator, but it has no equals key —
only +, -, *, /. The character is typing on the CoCo keyboard while the calculator's
display shows a stack of numbers. A thought bubble from the character reads
"3 ENTER 4 ENTER + ..." The vibe is curious, not confused.

**chapter10-2** (aside)
Two columns side by side. Left column "Ordinary": "3 + 4 =" with an equals key circled.
Right column "RPN": "3 ENTER 4 ENTER +" with no equals key. The stack is drawn as a
column of blocks beside the RPN column, growing as each value is entered.

**chapter10-3** (small)
CoCo character typing on the keyboard with a stack of numbered blocks growing beside the
screen. The screen shows "7" after typing "3 4 +". The character looks pleased — the
calculator works!

---

## Chapter 11 — Anywhere on Screen

| File | Type | Done |
|------|------|------|
| `chapter11-1.png` | opener | ✅ |

**chapter11-1** (opener)
The CoCo screen drawn as a 32×16 grid of numbered cells, like graph paper. The CoCo
character is standing beside it holding a ruler, pointing at a specific cell (col 10,
row 3) where the letter C sits. A dotted line runs from the character's finger to the
cell. Expression: proud and precise.

---

## Chapter 12 — The Guessing Game

| File | Type | Done |
|------|------|------|
| `chapter12-1.png` | opener | ✅ |

**chapter12-1** (opener)
CoCo character with a mischievous grin, hiding a number card (showing "7") behind its
back. The screen in the background shows "GUESS MY NUMBER" with a blinking cursor
beside "GUESS: ". The character's expression says "I know something you don't."

---

## Chapter 13 — Getting It onto Your CoCo

| File | Type | Done |
|------|------|------|
| `chapter13-1.png` | opener | ✅ |

**chapter13-1** (opener)
CoCo character on a workbench beside a real Color Computer, triumphantly pressing a
key. The screen is glowing with the "GUESS MY NUMBER" title. A USB cable trails off to
a laptop in the background. The character is holding a microSD card in one hand and a
floppy disk in the other, looking pleased.
