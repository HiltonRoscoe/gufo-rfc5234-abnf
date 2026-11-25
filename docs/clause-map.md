# Clause-to-phase map

RFC 5234, STD 68, January 2008. Augmented BNF for Syntax Specifications: ABNF. No corrigendum is in force. The obsoleted edition is RFC 4234 (October 2005).

The pinned copy is `references/rfc5234.html`, the HTML rendering of that RFC. The tracks URI is `https://www.rfc-editor.org/rfc/rfc5234`. `ontology/extracted-manifest.txt` is the gate's re-extraction. Heading ids in that file follow the anchors the extractor can see. Clause numbers in `ontology/clauses.ttl` are the RFC section numbers.

The factory copyright switch is `w3c` because the text is free to copy and its conformance words are the RFC 2119 words. The publication is an IETF Standard. It is not a W3C Recommendation.

## How this ontology refers to others

The spine imports `http://purl.org/nemo/gufo#` and `https://hiltonroscoe.com/ns/gufo/markup#` only. Those two imports are not rows below. The queue edge is markup.

| Document | Cited edition | Ontology and modeled edition | Test and row |
|---|---|---|---|
| markup | the middle ontology | `https://hiltonroscoe.com/ns/gufo/markup#` | Import, already on the spine. Publication, formal language, constraint, violation, amends, and alignsWith stay there |
| ANSI X3.4-1986 | US-ASCII, 1986 | no ontology | T4. Citation. `abnf:usAscii` is a `markup:ReferencedPublication`. The code chart is not pinned. No character-code class is declared |
| RFC 4234 | October 2005, obsoleted | none. This ontology models RFC 5234, January 2008 | T4. Citation. `abnf:rfc4234`. Not an import and not a subclass |
| RFC 733 | November 1977 | none | T4. Informative citation. `abnf:rfc733` |
| RFC 822 | August 1982 | none | T4. Informative citation. `abnf:rfc822` |

T5, before the axioms in `ontology/language.ttl`:

- `abnf:AugmentedBnf` subclasses `markup:FormalLanguage`. No owner axiom is false of this class. A formal language is the rule-set a publication defines, and the publication is a different individual. Its constituents are productions, abstract syntax, and constraints.
- `abnf:Rule` is an abstract individual (`rdfs:subClassOf gufo:AbstractIndividual`). It is not a subclass of `markup:Constraint`. This owner axiom is false of the class: applying a constraint yields a `markup:Violation` of an endurant (`markup:violationSubject` ranges over `gufo:Endurant`). A production and a constraint are different constituents. The match is string induction, recorded for clauses 2.3 and 3.1–3.8 and 3.10, because OWL 2 DL does not state that induction. The ontology does not state that the match is a `markup:Violation` of an endurant. A subject string is not that endurant. `abnf:hasRule` relates the language to the rule. No second constraint class. No import of a missing owner.
- `abnf:CoreRule` subclasses `abnf:Rule`. No owner axiom is false of this class. Appendix B keeps the convenience lexicon separate from the metalanguage's formal status.

ABNF is a formal language. A rule is an abstract individual. The match is recorded. Later specifications cite `https://hiltonroscoe.com/ns/gufo/abnf#`. They do not re-axiomatize ABNF.

## Phases

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` | None. The spine declares no domain class |
| P2 | `ontology/language.ttl` | The leaves below. Examples are `ontology/language-abox.ttl` |

## Leaves

A section with children is a leaf only when its opening states a norm. Sections 2, 3, and 6 open with the next heading, so they are not leaves. Appendix B's opening states that the core rules are separate from the metalanguage, so it is a leaf.

| Clause | Status | What carries it |
|---|---|---|
| 1 Introduction | encoded | `abnf:AugmentedBnf` |
| 2.1 Rule Naming | recorded | The name is a character sequence, not the rule. Case-folding is not an OWL IRI |
| 2.2 Rule Form | encoded | `abnf:Rule` |
| 2.3 Terminal Values | recorded | Integer terminals. The US-ASCII chart is not pinned. The match is not OWL 2 DL |
| 2.4 External Encodings | recorded | The text places encodings outside the notation |
| 3.1–3.8, 3.10 Operators | recorded | The match: induction over sequences, counts, and alternatives. OWL 2 DL does not state it |
| 3.9 Comment | recorded | A comment is source text, not a rule |
| 4 ABNF Definition of ABNF | recorded | The concrete syntax spells a rule. The rule is not that spelling |
| 5 Security Considerations | recorded | The section states no syntax rule |
| 6.1 Normative References | recorded | Citation of ANSI X3.4-1986. No import |
| 6.2 Informative References | recorded | Citations of RFC 733 and RFC 822. No import |
| A Acknowledgements | recorded | Names contributors. States no syntax rule |
| B Core ABNF of ABNF | encoded | `abnf:CoreRule` |
| B.1 Core Rules | recorded | The individuals exist. The terminal sequences they match stay recorded |
| B.2 Common Encoding | recorded | Network virtual ASCII is an external encoding, not a class |

The pinned RFC states no `MUST`, `MUST NOT`, `REQUIRED`, `SHALL`, or `SHALL NOT` sentence. `ontology/provisions.tsv` is empty.

## Type / token

The language is one abstract individual, `abnf:rfc5234Language`. The publication `abnf:rfc5234` defines it and is not that individual. A rule of the metalanguage's own definition is an abstract individual related by `abnf:hasRule`. A core rule is an abstract individual of `abnf:CoreRule` and is not a rule of that definition. The character sequence that spells a rule is not the rule.
