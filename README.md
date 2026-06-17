# caveflow

Caveman talk + symbol algebra. Same brain, fewer tokens, zero ambiguity in the links between steps.

## What it does

Base: caveman compression (drop articles, filler, pleasantries, hedging; fragments OK; code/errors/API names verbatim).

Add-on: **every link between 2 semantic behaviors becomes a symbol, never a word.** Sequence, dependency, branch, type, condition, criticality, context — each gets one fixed symbol instead of a connector phrase.

## Why each symbol — the reasoning

Every symbol here was picked because it already means roughly the same thing somewhere a reader has seen it before — math, code, or everyday writing. Zero new shapes to memorize, just one consistent job assigned to each.

### `->` THEN — sequence, pipeline step

Already universal: function mapping in math (`f: A -> B`), state-transition and pipeline diagrams, shell pipes, UML activity arrows. Left-to-right reading order already matches before-to-after in time. No shape reads "this, then that" faster than an arrow pointing forward.

### `<-` FROM — receives, produced-by

The same primitive as `->`, just reversed — recognizable by direction alone, no new shape to learn. Matches the assignment operator in R (`x <- value`, "x receives from the right") and dependency-graph notation where the consumer points back at its source. Lets you write the *receiving* side first — "dashboard, sourced from the test result" — without restructuring the sentence into a forward pipeline.

### `&` AND — parallel, both required

Means "and" in boolean logic, in `&&` across almost every programming language, and in plain prose ("Bob & Alice"). Zero learning curve in either direction.

### `|` OR — alternative, branch

OR in regex (`a|b`), bitwise OR in code, the Unix pipe people's first CLI experience already trained as "send it down a path." The vertical bar visually splits two options sitting side by side — it looks like a fork.

### `::` IS — type, category

Borrowed straight from type-annotation syntax: Haskell (`x :: Int`), Rust/C++ scope resolution (`Module::Item`). A double colon reads as heavier and more definitive than a single colon, which usually just introduces a label — so it separates "this IS that type" from "here's a value."

### `?` IF — condition gate

The most universally recognized punctuation for a question across any language using Latin punctuation, and it already doubles as the ternary operator (`a ? b : c`) in nearly every C-family language. Fastest possible parse for "this needs a check."

### `!` MUST — critical, blocking

Already the universal sign for urgency outside programming too — hazard signs, traffic signs, packaging. Inside code `!` is overloaded (negation in C-family languages) — which is exactly why this notation deliberately claims it for ONE job only (critical/blocking) and routes negation entirely to the word **NOT**, removing the overload instead of competing with it.

### `@` AT — context, scope, location

Universal "located at" from email addresses and social-media mentions — everyone already reads it as "at" with zero training. Matches decorator/annotation syntax in Python (`@decorator`) and Java (`@Override`): "this attaches context to what follows."

### Why NOT instead of a negation symbol

Every negation-symbol candidate already carries a conflicting primary meaning somewhere widely used: `!` means critical here (and means "loud" or factorial elsewhere), `~` means approximate in math and diff tools, `¬` is the mathematically correct symbol but unrecognized outside formal logic and impossible to type on most keyboards, `-` reads as subtraction or a literal hyphen inside a word. No shape clears the "instantly and unambiguously NOT" bar the way `->` clears "leads to." Spelling out **NOT** in full is the one place this notation refuses to compress, because silently flipping a meaning on a fast skim is the one failure mode it can't afford.

## Pattern

Sequence:
```
createUserAPI -> createUserController -> createUserService -> createUserRepository -> createAllTests -> executeAllTests
```

Reverse dependency:
```
dashboard <- resultOfAllTests
```

Mixed:
```
input ? valid -> save | reject
UserService :: REST
DROP TABLE users !destructive
bug @AuthMiddleware:42
token expired NOT handled -> add check
```

## Levels

`lite` — symbols only where a chain is explicit, sentences stay clean.
`full` (default) — fragments + symbols wherever a link exists.
`ultra` — symbols replace conjunctions everywhere, near telegraphic.

## Auto-clarity

Drops to normal prose for security warnings, irreversible-action confirmations, chains of 3+ ops with genuinely unclear order, and when the user asks to clarify. Resumes after.

## Invoke

```
caveman mode / caveflow / modo grunt   → turn on (full)
stop caveman / normal mode             → turn off
```

## See also

- [`SKILL.md`](./SKILL.md) — full instructions
- Based on [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)

