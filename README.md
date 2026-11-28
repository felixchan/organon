# Organon

> _A grammar for thinking._

The Organon is a tool for exploring ideas with AI. Modeled after the
natural mind, it turns ways of thinking into a set of named moves and
skills that can be combined and directed. It lets a person traverse an
idea: moving between abstraction and detail, shifting perspectives,
taking it apart, or connecting it with something distant. These
movements transform the idea and make room for emergence: patterns,
meanings, and possibilities arising from how parts and the whole
interact.

It is a skill for Claude Code and Codex.

## How to use

1. Start the session with `/organon` in Claude Code, or `$organon` in
   Codex. This loads the deck.
2. After that, use the words inline, in any message. No command is
   needed again in that session.

To have the deck loaded from the first message without the command,
see "Always on" under Install.

## The deck

There are four kinds of word:

| Kind | What it is |
| ---- | ---------- |
| Move | one step; it happens once |
| Stance | a rule that stays on until `drop`, with things it forbids |
| Lens | a set of ideas from elsewhere, used to look at the subject |
| Program | a saved sequence of moves |

And twelve **terms**: things a subject has. Type a term alone to find
it in the subject.

### Moves

**Travel**: stand somewhere else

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

**Shape**: change the form

| Move | Does |
| ---- | ---- |
| `split` | take it apart along its natural joints; separate questions that were fused |
| `compress` | say it in one breath |
| `expand` | the same idea, longer: unfold it |
| `mint` | name it; make it a law |

**Sight**: see it another way from where you are

| Move | Does |
| ---- | ---- |
| `gestalt` | find the one shape across everything on the table |
| `blindspot` | make the ignored, or the absent, the subject |
| `lens` | look through a named set of ideas: `lens NAME` |
| *a term* | find it in the subject |

**Judge**: weigh it

| Move | Does |
| ---- | ---- |
| `steelman` | the strongest opposing case |
| `crux` | what this depends on; what would change the conclusion |
| `audit` | check it against the rules it must meet: a spec, a constitution, a settled record |

**Relate**: connect it with something else

| Move | Does |
| ---- | ---- |
| `combine` | two things into one frame |
| `connect` | the path between two distant things |
| `collide` | thesis × antithesis; report what survives |
| `rhyme` | where this has appeared before |
| `borrow` | take a mechanism from one field into another |
| `metaphor` | find or inspect the analogy |

**Navigate**: keep track of the conversation

| Word | Does |
| ---- | ---- |
| `park` | set the current thread aside; go elsewhere |
| `back` | return to the most recently parked thread |
| `where` | report position: the current subject, what is parked, how we got here |

**Wildcard**

| Word | Does |
| ---- | ---- |
| `idk` | tell me what I do not know I need to know; the model picks the gap and the move that shows it |

### Terms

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

### Stances

Start one with `hold STANCE`; end it with `drop`.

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

### Programs

Name one with a subject: `PROGRAM SUBJECT`.

| Program | Steps |
| ------- | ----- |
| `root` | down until axioms · audit each · rebuild upward |
| `ladder` | up until it breaks · down until it breaks · report every rung and what lives there |
| `distill` | gather constraints · collide them · mint what survives as law |
| `autopsy` | take the failure · find the mechanism · mint the failure mode · add to the guards |
| `explore` | in and out · mechanism · gestalt; the subject chooses the cuts; what refuses to fit is the finding |
| `anatomy` | mechanism · split · mint: identity, primitives, parts, the whole, dimensions, relations, mechanism, names; report the irregular as found |
| `slice` | split by dimension · options for the cuts · the blindspot of each · pick the cut the question names, compose at most two |
| `variety` | options N under exclusion: each variant differs from every earlier one at the root |
| `spectrum` | split each slot into the family of things it can be · mint the open dimensions the results vary along · give each slot a cell in those dimensions before anything is written · options inside the cell · count the spread · mint the names last |

### Grammar

| Form | Means |
| ---- | ----- |
| `MOVE, then MOVE` | run the moves in order |
| `up N` · `options N` · `as WHO` · `from WHEN` · `lens NAME` | a move with a parameter |
| `MOVE each` | run the move on every part |
| `collide A × B` | cross two things |
| `TERM` · `TERM of SUBJECT` | find the term in the subject |
| `hold STANCE` · `drop` | turn a stance on, turn it off |

## Methods

Two longer methods sit beside the deck.

| Method | What it does | Status |
| ------ | ------------ | ------ |
| Spectrum | Ask an AI for ten ideas and you often get ten versions of the same one. Spectrum makes sure all ten ideas are unique, and that together they cover the full range of possibilities. | Ready: [spectrum.md](spectrum.md) |
| Derivation | Produces emergent ideas from a fixed set of starting conditions. Each step branches out from the results of the last, so the final ideas can end up far from where they began. | Coming soon |

## Install

### Claude Code

```bash
git clone https://github.com/felixchan/organon ~/.claude/skills/organon
```

**Always on:** to load the deck in every session of a project, add
these lines to the project's `CLAUDE.md`:

```
@~/.claude/skills/organon/SKILL.md
@~/.claude/skills/organon/programs.md
```

### Codex

```bash
git clone https://github.com/felixchan/organon ~/.agents/skills/organon
```

If `$organon` does not appear, restart Codex.

**Always on:** Codex's `AGENTS.md` has no import, so paste the text of
`SKILL.md` and `programs.md` into it.

### Both

Clone it once for Claude Code, then link it for Codex:

```bash
ln -s ~/.claude/skills/organon ~/.agents/skills/organon
```

## License

MIT. See [LICENSE](LICENSE).
