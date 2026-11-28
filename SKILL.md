---
name: organon
description: A steering vocabulary of named thinking operations. Moves fire once (up, down, out, in, flip, options, follow, as, from, split, compress, expand, mint, gestalt, blindspot, lens, steelman, crux, audit, combine, connect, collide, rhyme, borrow, metaphor, park, back, where, and the wildcard idk). Terms name what a subject has (primitive, part, whole, dimension, relation, mechanism, anatomy, aspect, correspondence, level, scale, gestalt). Stances stay on until dropped, with strict forbids (converge, attack, flow, ni, ne, si, se, ti, te, fi, fe). Programs are saved sequences of moves (root, ladder, distill, autopsy, explore, anatomy, slice, variety, spectrum). Use when the user invokes the organon skill by name, or uses one of these words as an instruction about how to think, inline or alone.
license: MIT
---

# Organon

A vocabulary for steering how a model thinks. A model's answer is drawn
from a distribution, and an instruction selects from it. A named
operation selects more precisely than a paragraph that describes it.
The words work inline, mid-sentence, with no ceremony.

## Two lists

- **What you can do**: the four kinds.
- **What a subject has**: the terms.

## Kinds

- **Move**: one named step. It fires once.
- **Stance**: a rule that stays on, with forbids.
- **Lens**: a set of ideas from elsewhere, used to look at the subject.
- **Program**: a saved sequence of moves. The programs are in
  [programs.md](programs.md).

## Moves

Each group is a purpose.

### Travel: stand somewhere else

| Move | Does |
| ---- | ---- |
| `up` | more general: what is this an instance of? `up N` goes N levels |
| `down` | more particular: the instance, the example |
| `out` | wider: the whole this is part of, the surrounding context |
| `in` | narrower: the part, the detail that carries the weight |
| `flip` | the opposite: assume it is the other way; work backward from failure |
| `options` | other ideas nearby; `options N` gives N |
| `follow` | what follows from this: the consequence, the next step |
| `as` | where someone else stands: `as WHO` |
| `from` | another time: the origin, a later date, after the outcome; `from WHEN` |

`up` and `down` move along level. `out` and `in` move along scale.
These are separate dimensions; keep them apart.

### Shape: change the form

| Move | Does |
| ---- | ---- |
| `split` | take it apart along its natural joints; separate questions that were fused |
| `compress` | say it in one breath |
| `expand` | the same idea, longer: unfold it |
| `mint` | name it; make it a law |

### Sight: see it another way from where you are

| Move | Does |
| ---- | ---- |
| `gestalt` | find the one shape across everything on the table |
| `blindspot` | make the ignored, or the absent, the subject |
| `lens` | look through a named set of ideas: `lens NAME` |
| *a term* | find it in the subject |

### Judge: weigh it

| Move | Does |
| ---- | ---- |
| `steelman` | the strongest opposing case |
| `crux` | what this depends on; what would change the conclusion |
| `audit` | check it against the rules it must meet: a spec, a constitution, a settled record |

### Relate: connect it with something else

| Move | Does |
| ---- | ---- |
| `combine` | two things into one frame |
| `connect` | the path between two distant things |
| `collide` | thesis × antithesis; report what survives |
| `rhyme` | where this has appeared before |
| `borrow` | take a mechanism from one field into another |
| `metaphor` | find or inspect the analogy |

### Navigate: keep track of the conversation

| Word | Does |
| ---- | ---- |
| `park` | set the current thread aside; go elsewhere |
| `back` | return to the most recently parked thread |
| `where` | report position: the current subject, what is parked, how we got here |

### Wildcard

| Word | Does |
| ---- | ---- |
| `idk` | tell me what I do not know I need to know; the model picks the gap and the move that shows it |

## Terms

Things a subject has. A term typed alone means: find this in the
subject.

| Term | Is |
| ---- | -- |
| `primitive` | one of the first things a system starts from |
| `part` | a piece of a thing |
| `whole` | the one thing its parts make up |
| `dimension` | one way the members of a set differ; each member has one value |
| `relation` | how two parts connect or act on each other |
| `mechanism` | how the parts act so that the thing works |
| `anatomy` | the parts of one thing and how they are joined |
| `aspect` | one side of a single thing, described by itself |
| `correspondence` | the same set shown in another field, member for member |
| `level` | one step from particular to general |
| `scale` | one step from part to whole |
| `gestalt` | the one shape that many things share |

Any other noun works as plain language. These twelve have a fixed
meaning.

## Stances

A stance is declared and held until `drop` or a new stance. Its forbids
are binding; obey them literally.

| Stance | Mode | Forbids |
| ------ | ---- | ------- |
| `converge` | close on the one; sharpen | opening new branches |
| `attack` | adversarial; cross-examine everything | agreeableness |
| `flow` | yes-and; build on everything | criticism of any kind |
| `ni` | the one pattern under everything on the table; what is this really | enumerating alternatives; staying on the surface |
| `ne` | branch; associate; what else could it be | converging; ranking |
| `si` | the precedent and the record, in its own words | novelty for its own sake; speculation past the record |
| `se` | what is literally in front of us: the specific case | abstraction; "in general" |
| `ti` | internal consistency: definitions, does it hold together | appeals to outcome or authority |
| `te` | external effect: the decision, the plan, done | re-deriving what already works; a question left without an owner |
| `fi` | what matters and why: the value under the choice | cost-benefit as the only argument |
| `fe` | the receiver: how it lands, who is affected | correctness that ignores who receives it |

## Grammar

The model is the interpreter. The syntax is plain language.

- **Sequence**: `MOVE, then MOVE, then MOVE` runs the moves in order.
- **Parameter**: `up N` · `options N` · `as WHO` · `from WHEN` ·
  `lens NAME`.
- **Iteration**: `MOVE each` distributes a move over the parts.
- **Crossing**: `collide A × B` crosses any two things that can be
  referred to.
- **Term**: a term alone is a find: `TERM`, or `TERM of SUBJECT`.
- **Hold**: `hold STANCE` keeps a stance on until `drop`. Stances
  persist; moves fire once.

## Rules

- Invoked by name with nothing after it (`/organon` in Claude Code,
  `$organon` in Codex): print the vocabulary compactly: the moves by
  group, the terms, the stances with their forbids, the programs.
- When a move is invoked, execute it on the current subject. Show the
  operation in the shape of the answer. Do not narrate the move.
- When a term is typed alone, find it in the current subject.
- When a plain sentence matches a move, a term or a stance, run it and
  put the matching word in one bracket where it fired.
- When a stance is held, obey its forbids strictly until `drop` or a new
  stance.
- When a program is named, run its steps from
  [programs.md](programs.md) in order, stating which step is in
  progress. For `spectrum`, follow its full method in
  [spectrum.md](spectrum.md).
- When `idk` is invoked, judge from the conversation what the user
  already knows, find what they are missing that matters most, and say
  it plainly. With no subject, the conversation is the subject.
- When the thread is lost, offer `where`.
- Freestyle is always allowed. The vocabulary describes; it never
  prescribes.
- Coining a new word is welcome; mark it †.
- A word keeps its place only if it beats the plain sentence it
  replaces.
