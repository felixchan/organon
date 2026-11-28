# Spectrum

A method for making a fixed set of slots cover a whole field: each slot
gets a different thing, and together they span the full range.

## When to use it

There is a fixed set of slots, and each slot needs one thing: a name, an
object, an event, a line. Together the slots must cover the whole field,
and each thing must fit its own slot's facts.

## Why it is needed

Asked for one thing, a model returns the likeliest thing. Asked many
times, it returns the likeliest thing many times. Asking it to be
creative or varied adds noise around the same centre. The spread has to
be decided before the model writes, and handed to it.

## The three parts

1. **A slot is a family.** Write down everything the slot can be, so the
   obvious member is one among several. Seven readings widen almost any
   slot: the thing itself · its kin · what is made of it · its remains ·
   what it does · what it leaves behind · the conditions around it.
2. **Open dimensions, shared by every slot.** They describe the output.
   The whole field lives in these dimensions, and any slot may land
   anywhere in them. A fixed set covers a field only as its slots
   crossed with open dimensions.
3. **The facts choose the cell.** A cell is one member of the slot's
   family at one point in the dimensions. Each slot's facts choose its
   cell. One or two facts lead and the rest stay quiet, and the leading
   fact changes from slot to slot. One rule applied to every slot gives
   one idea.

## The steps

| Step | Do | It leaves |
| ---- | -- | --------- |
| 1 | `split` each slot into its family | a table: slot, members |
| 2 | `mint` the open dimensions, about a dozen values each | two or three lists |
| 3 | write what each fact can mean | a short dictionary |
| 4 | give each slot a cell before anything is written | a ledger with empty text |
| 5 | `options` inside the cell, then pick one | the text |
| 6 | tag every result, count the spread, fill the empty cells | a checked ledger |
| 7 | `mint` the names last | the set |

Steps 1 to 3 are the palette. It is written once per subject.

Step 4 runs in either direction. Write candidates freely, tag each with
its cell, then pick so that no slot and no group repeats a cell. Or pick
each slot's cell first and write into it.

## The checks

- **One plain sentence.** The result can be said with no decorating
  adjective.
- **The swap.** It could not sit in another slot unchanged.
- **Its reason.** One line from the slot's facts accounts for it.
- **The count.** Counted with code: every slot filled once, no name
  twice, no cell repeated inside a group.
- **The neighbours.** It shares no word and no kind with what stands
  beside it.

## Rules

- Two unlike things together make a thing particular. A decorating
  adjective does not.
- Keep the slot's situation and change the object. The same object made
  bigger or smaller is the same object.
- A reaction to one draft applies to that draft.
- Count with code.

## When a prompt runs unattended

The spread goes into the prompt as an input.

- **Code picks the cell.** From the slot's facts and a seed, code
  chooses the family member, the value on each open dimension and the
  leading fact. The model receives them as plain fields and words them.
- **Stable.** The same facts give the same cell, so a result does not
  change when it is generated again.
- **A recent list.** What was used lately is excluded, so a series does
  not repeat.
- **Examples from other cells.** Examples in the prompt come from cells
  unlike the one asked for. An example from the same cell gets copied.
- **Many at once when drafting.** Ten candidates in one call differ more
  than one candidate in each of ten calls, because the model can see
  what it has already written.
