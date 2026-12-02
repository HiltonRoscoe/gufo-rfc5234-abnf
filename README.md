# gUFO-RFC 5234 ABNF

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/abnf#`. Turtle prefix `abnf`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness. Add them here only when this specification needs them.


## Edition

RFC 5234, STD 68, January 2008. Augmented BNF for Syntax Specifications: ABNF. No corrigendum is in force. RFC 4234 (October 2005) is the obsoleted edition, cited and not imported. The normative reference is ANSI X3.4-1986 (US-ASCII); the code chart is not pinned. Informative citations are RFC 733 and RFC 822.

The pinned copy is `references/rfc5234.html`. The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file there and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. `gufo-harness-html` is already a test dependency. A PDF edition adds `com.hiltonroscoe.gufo:gufo-harness-pdf` and is not part of that comparison.

## Gate


```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the spine question list. `cq/language-cq.ttl` is the phase-2 list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `abnf:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.


## Layout

```
references/                    pinned edition (PDF files are gitignored)
ontology/foundational.ttl      Phase 1 spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl Phase 1 examples. Empty
ontology/language.ttl          Phase 2. The formal language and the rule
ontology/language-abox.ttl     The publication, the language, and the rules
ontology/clauses.ttl           leaf manifest
ontology/coverage.ttl          one Coverage- entry per leaf
ontology/extracted-manifest.txt  re-extraction of references/
ontology/provisions.tsv        requirement rows from that extraction
cq/                            competency-question catalogs the gate executes
docs/clause-map.md             clause to phase map
tests are under src/test/java
skills/ontology-inconsistency-triage/
ci/gate.ps1
```

Write the clause map before adding a class. Generation declares no domain class. Do not fill the empty spine with a `gufo:Kind` of `gufo:Object`. For each construct that also exists in another ontology, record import, subclass, alignment, citation, or a shared third ontology in the module comment before the axiom. Modules of this specification import one another. Do not add classes to another specification's namespace.

Each later phase is one module, one A-box, one catalog, and one gate test. A normative production is encoded, or recorded with a rationale that names an expressivity limit.

## Event-B

RFC 5234 stays in OWL. The repository adds no Event-B context, machine, coverage registry, or Rodin job. The edition defines a notation for grammars. This ontology declares no `gufo:EventType`, and the pinned text states no error code that would guard an event. `ontology/provisions.tsv` is empty.

The closure of `https://hiltonroscoe.com/ns/gufo/abnf#language` is that document, the spine `https://hiltonroscoe.com/ns/gufo/abnf#`, gUFO, and `https://hiltonroscoe.com/ns/gufo/markup#`. Markup stays unrefined: its README on `main` records that its classes classify individuals that are present together. The classes this closure contributes are `abnf:AugmentedBnf`, `abnf:Rule`, `abnf:CoreRule`, and the markup publication and language classes. A terminal value, a character, a string, an encoding, and a parser are absent from that closure. ANSI X3.4-1986 is the citation `abnf:usAscii`. The code chart is not pinned. The match of a rule stays string induction over those terminals. The ontology keeps the rule an abstract individual and keeps that match off `markup:Violation`, whose subject is an endurant.

A leaf can be refined only when its closure document is fixed and a passage changes a value whose class that closure declares. Clauses 1, 2.2, and B address `abnf:AugmentedBnf`, `abnf:Rule`, and `abnf:CoreRule`, all declared in the language document. Their passages classify those individuals or order parts that are present together. Every other leaf has no `cov:addressedBy`, and neither declaring document annotates a class with that clause number, so the leaf contributes no carrier. The two declaring documents are `https://hiltonroscoe.com/ns/gufo/abnf#` and `https://hiltonroscoe.com/ns/gufo/abnf#language`.

| Clause | Reading |
|---|---|
| 1 | Language document, addressed by `abnf:AugmentedBnf`. The introduction classifies the notation. Appendix B is a convenience kept separate from the metalanguage. `abnf:AugmentedBnf` stays a subclass of `markup:FormalLanguage`, disjoint from `abnf:Rule` and from `markup:NormativePublication`. The individuals are present together. |
| 2.1 | No carrier. A rule name is a character sequence, and spellings that differ only by case name one rule. The sequence lies outside the closure. The rule stays the abstract individual. |
| 2.2 | Language document, addressed by `abnf:Rule`. A definition has the shape name, elements, line ending, present together. That shape is a form, and it assigns no later phase. `abnf:Rule` stays an abstract individual, disjoint from the publication. |
| 2.3 | No carrier. A rule denotes a string of non-negative integers. A quoted literal denotes the same strings under either letter case. The denoted string lies outside the closure. The US-ASCII chart stays a citation. |
| 2.4 | No carrier. The same grammar has more than one external encoding, and the edition places that choice outside the notation. The leaf names no single encoding as the after-state. |
| 3.1 | No carrier. Concatenation denotes an ordered string of contiguous terminal values, and parsing consumes that string. Implicit linear white space is absent from the notation; the notation simply requires the grammar to write any such space itself. The terminal lies outside the closure. |
| 3.2 | No carrier. Alternatives accept one element or another. The accepted element is a rule name or a terminal, and the terminal lies outside the closure. |
| 3.3 | No carrier. A later `=/` definition adds alternatives to a rule that already has some. That addition is a before and an after. The leaf addresses no class. An added alternative may be a terminal, which lies outside the closure. The rule stays a different individual from the alternative it gains. |
| 3.4 | No carrier. A value range denotes any integer in a closed interval. The integer lies outside the closure. |
| 3.5 | No carrier. A parenthesized group is one element whose contents are ordered and present together. That order is a shape of the element. The group's match is the same terminal string as concatenation and alternatives. |
| 3.6 | No carrier. A variable repetition denotes a count of an element between a minimum and a maximum. The default maximum is unbounded. The counted sequence lies outside the closure. |
| 3.7 | No carrier. A specific repetition denotes a fixed count of an element, the same denotation as a variable repetition whose bounds are equal. The counted sequence lies outside the closure. |
| 3.8 | No carrier. An optional sequence denotes the grouped elements or the empty sequence. The empty sequence lies outside the closure. |
| 3.9 | No carrier. A comment is source text written beside the rules. It stays source text. |
| 3.10 | No carrier. Precedence orders how the co-existing operators of one expression build its match. The operator list is a shape of the expression. The match that precedence builds lies outside the closure. |
| 4 | No carrier. The concrete syntax is a grammar of rules that are present together. Those rules are the `abnf:hasRule` individuals of the language. The character sequence that spells a rule stays outside the rule. A note that a ruleset might need preprocessing names no single after-state. |
| 5 | No carrier. The section states that security considerations are irrelevant here, and it states no syntax rule. |
| 6.1 | No carrier. The normative reference is the citation `abnf:usAscii`. |
| 6.2 | No carrier. RFC 733 and RFC 822 are the citations `abnf:rfc733` and `abnf:rfc822`. |
| A | No carrier. The appendix names contributors. The history of removing list notation is already settled in this edition; the current notation is the grammar in clause 4. |
| B | Language document, addressed by `abnf:CoreRule`. A core rule is a rule, and `abnf:hasRule` keeps the metalanguage's own definition separate from that convenience lexicon. The opening limits those rules to 7-bit ASCII or a superset. That encoding is the external choice clause 2.4 places outside the notation, and the matched terminal lies outside the closure. |
| B.1 | No carrier. Each core rule is an individual of `abnf:CoreRule`. The terminal sequence it denotes lies outside the closure. The caution about linear white space in mail headers states advice to authors of other grammars. |
| B.2 | No carrier. Network virtual ASCII and network byte order are an external encoding. Sending the higher-valued byte first would consume a byte, and the closure has no byte class. `abnf:OCTET` is a core-rule individual, which is a production, and it is distinct from a byte. |

The OWL modules are the whole formalization. Rodin is not asked to discharge a development, because this repository contains none.
