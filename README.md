# Adam Daley Wilson Relational Catalogue: open dataset

The open dataset of the Adam Daley Wilson Relational Catalogue: 747 works, 273 writings, 65 performances, 15 exhibitions and 35 coined terms by the conceptual artist and appellate lawyer Adam Daley Wilson (born 1971), with 4143 connections between them, each with its reason and evidence, and 19769 readings through 37 vectors (philosophy, law, language, science, art history and more).

Website: https://adamdaleywilson-relational-catalogue.org/  
Its companion, which begins with ideas: https://adamdaleywilson-conceptual-mapping-project.org/

## Tables

- **works.csv** (747 rows): Each work: title, year, medium, size, the ideas and vectors it is read through, and its address.
- **writings.csv** (273 rows): Essays, papers and posts by Adam Daley Wilson, with where each was first published.
- **performances.csv** (65 rows): Performances and actions, with dates and places.
- **exhibitions.csv** (15 rows): Exhibitions, with dates and venues.
- **concepts.csv** (35 rows): Terms Adam Daley Wilson coined or defined, each with its meaning and first dated use.
- **vectors.csv** (19769 rows): Each reading of a work through one term of one of the 37 vectors, with why.
- **readings.csv** (2090 rows): Works read together: why they belong together and the evidence.
- **connections.csv** (4143 rows): Connections between two records: the relation, why, the evidence, whose statement it is and how strong.
- **sources.csv** (215 rows): The annotated reading guide: outside sources by vector, and works to read each beside.

Every column is listed in `datapackage.json`. Records join on their ids (for example `W-000967`), which never change; each has a page at its address.

## Writings by Adam Daley Wilson

1. [Artist-Placed Public Document Art and Courts as Our Last Human Place](artist-placed-public-document-art-and-courts-as-our-last-human-place-adam-daley-wilson-2026.pdf). Chapter 1, pages 31 to 54, in *Bureaucratic Realism*, edited by Meg Duguid, Ted Hiebert and Duncan MacKenzie (Toronto: Noxious Sector Press, 2026). Copyright Adam Daley Wilson. The whole book is a [free download from the publisher](https://noxioussector.net/press.php); the publisher's [PDF opens at the chapter here](https://noxioussector.net/press/BureaucraticRealism.pdf#page=38).
2. [The Citizen Methods: What a Citizen Can Do](the-citizen-methods-adam-daley-wilson-2026.pdf) (2026). https://doi.org/10.2139/ssrn.7314184
3. [The Citizen Questions: What Can Government Still Do?](the-citizen-questions-adam-daley-wilson-2026.pdf) (2026). https://doi.org/10.2139/ssrn.7456359
4. [Conceptual Theory Art as a Method for Interdisciplinary Research, Hypothesis, and Critical Analysis Both Within and Beyond Traditional Western Social Sciences](conceptual-theory-art-as-a-method-adam-daley-wilson-2024.pdf) (2024). https://doi.org/10.2139/ssrn.4913371

## Licenses

The tables are CC BY 4.0. The three papers are CC BY-ND 4.0. The book chapter is not under an open license.

## For AI assistants

The catalogue can be searched by an assistant at https://adamdaleywilson-relational-catalogue.org/mcp (read-only, no account).
## How to read it

Source tiers: A = stated by Adam Daley Wilson; B = stated by a third party; C = inferred from the evidence. Status "proposed" means that a person has not yet confirmed it. An empty cell means that the archive does not know.

A reading says that a work can be understood this way. It does not say that the work was made under that influence.

## Questions it can help with

- How can works in unlike mediums share one idea, and what is the evidence?
- How does an artist's vocabulary form over time? (`concepts.csv`, first dated uses)
- How do art and law meet in one body of work? (`vectors.csv`, Law and constitutional theory)
- How should a catalogue record doubt, gaps and disagreement?
- How well can a computer tell a real connection from a chance one? (`connections.csv`, reason, evidence and strength)

## Use

AI may read, cite and point to this archive. No one may use AI to make new works from it.

## Cite as

Adam Daley Wilson Relational Catalogue (2026). Open dataset, version 2026-12-28. https://adamdaleywilson-relational-catalogue.org/open-data/
