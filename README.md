# Adam Daley Wilson Relational Catalogue: open dataset

The open dataset of the Adam Daley Wilson Relational Catalogue: 751 artworks, 300 writings, 59 individual performances, 15 exhibitions and 37 terms and ideas by the conceptual artist and appellate lawyer Adam Daley Wilson (born 1971), with 3,458 connections between them in the tables, each with its reason and evidence, and 19566 readings through 37 vectors (philosophy, law, language, science, art history and more).

Website: https://adamdaleywilson-relational-catalogue.org/  
Its companion, which begins with ideas: https://adamdaleywilson-conceptual-mapping-project.org/

## Tables

- **works.csv** (751 rows): Each work: title, year, medium and size, each with whose word it is and where it was read; what is not yet recorded; the ideas and vectors it is read through; and its address.
- **writings.csv** (273 rows): Essays, papers and posts by Adam Daley Wilson, with where each was first published.
- **performances.csv** (65 rows): Performances and actions, with dates and places. The column "counting" says which rows are individual performances, which are parts of a larger one, and which are second entries.
- **exhibitions.csv** (15 rows): Exhibitions, with dates and venues.
- **concepts.csv** (35 rows): Terms Adam Daley Wilson coined or defined, each with its meaning and first dated use.
- **vectors.csv** (19566 rows): Each reading of a work through one term of one of the 37 vectors, with why.
- **readings.csv** (2063 rows): Works read together: why they belong together and the evidence. Each reading has one permanent number.
- **reading_numbers.csv** (2093 rows): The permanent number of every reading of works together published here since December 28, 2026. A withdrawn reading keeps its number, which is never used again. The table published on December 29, 2026 and the copy at Zenodo of December 27, 2026 numbered most readings differently: find a number from either in its column, and the permanent number is in the first.
- **connections.csv** (3458 rows): Connections between two records: the relation, why, the evidence, whose statement it is and how strong. Every quotation in the evidence says whose words it is: the artist’s, on the work, a named third party’s, or this catalogue’s description. Where nothing outside the catalogue supports a reading, it says that it is our own.
- **mentions.csv** (677 rows): Records whose title, tag, post or photograph contains one of the artist’s terms. Plain mentions, not counted as connections.
- **sources.csv** (215 rows): The annotated reading guide: outside sources by vector, and works to read each beside.
- **places.csv** (39 rows): Places and institutions in the records, each with its Wikidata, Getty and VIAF number where one is known.
- **best-of-the-best.csv** (57 rows): The artworks that lead the catalogue: title, year, medium, size, address and photograph.
- **vectors.csv.zip**: vectors.csv, zipped because of its size; unzip it before use.
- **catalogue.json.zip**: every table above, except best-of-the-best.csv, in one JSON file, zipped; unzip it before use.

What the tables hold: all 751 artworks (4 works that the site keeps apart are listed without ideas or connections), 273 of the 300 writings and 35 of the 37 terms and ideas (the other writings and terms are kept apart on the site and are not in the tables); 65 rows for the 59 individual performances, because parts of larger performances and second entries have rows of their own; and 3,458 of the 16,151 recorded connections, the ones that say something about two records in the tables (a photograph of a work is not repeated). Of the 751 artworks in the table, 750 have a year, 678 a medium in a source’s own words (748 have a kind of medium) and 350 a size; the rest are named in the column not_yet_recorded.

Every column is listed in `datapackage.json`. Records join on their ids (for example `W-000967`), which never change; each has a page at its address.

## The artist

Adam Daley Wilson is a conceptual artist, appellate lawyer, and art and constitutional theorist. Born in the United States in 1971; lives and works in Portland, Maine. Represented by Engage Projects, Chicago, since 2020.

- Solo exhibitions, all in Chicago: *Already Gone* (Aspect/Ratio Projects, now Engage Projects, February 6 to March 13, 2021); *This Is Text Based Art* (Engage Projects, April 14 to May 26, 2023); *This Is Post-Theory Art* (Engage Projects, June 6 to July 18, 2025).
- Artforum listed two of them as "Must See" in Chicago: [*Already Gone*, 2021](https://web.archive.org/web/20210923153427/https://www.artforum.com/artguide/aspect-ratio-10824/already-gone-190781) and [*This Is Text Based Art*, 2023](https://web.archive.org/web/20230418080600/https://www.artforum.com/artguide/engage-projects-10824/this-is-text-based-art-209556). The gallery lists both on [its press page for Adam Daley Wilson](https://www.engage-projects.com/adam-daley-wilson-press.html).
- Reviews: Michel Ségard, New Art Examiner 35, no. 3 (2021), 44 to 47; Teddy Sandler, [Newcity Art, June 26, 2025](https://art.newcity.com/2025/06/26/the-artists-verdict-a-review-of-adam-daley-wilson-at-engage-projects/). Mousse Magazine showed [*This Is Text Based Art*](https://www.moussemagazine.it/magazine/adam-daley-wilson-engage-projects-chicago-2023/) in 2023.
- Chosen for Override, the public billboards of EXPO Chicago, April 2025.
- J.D., Stanford Law School, 1999. B.A., University of Pennsylvania, 1994. Judicial law clerk, U.S. Court of Appeals for the Third Circuit, 2004 to 2006. Associate, Gibson, Dunn & Crutcher, 2006 to 2009. [Credentials](https://adam-daley-wilson-law.com/credentials)
- Board of Trustees, Institute for Doctoral Studies in the Visual Arts, 2019 to 2020 and 2026 to the present.
- ORCID [0009-0007-2670-948X](https://orcid.org/0009-0007-2670-948X). Wikidata [Q142364983](https://www.wikidata.org/wiki/Q142364983).

## Writings by Adam Daley Wilson

1. [Artist-Placed Public Document Art and Courts as Our Last Human Place](artist-placed-public-document-art-and-courts-as-our-last-human-place-adam-daley-wilson-2026.pdf). Chapter 1, pages 31 to 54, in *Bureaucratic Realism*, edited by Meg Duguid, Ted Hiebert and Duncan MacKenzie (Toronto: Noxious Sector Press, 2026).
   - ISBN 9781990766084 (Art / Theory / Philosophy). Publisher's category, on the back cover with the ISBN: **Art / Theory / Philosophy**.
   - Canadiana 20260282456. Library of Congress classification N72.P6 B87 2026. Dewey 700/.4581.
   - Subjects given by Library and Archives Canada: Arts, Political aspects; Bureaucracy, Philosophy; Conceptual art. Genre: Essays.
   - The book's introduction, by Duncan MacKenzie, [discusses the chapter on pages 16 and 17](https://noxioussector.net/press/BureaucraticRealism.pdf#page=23).
   - The book is a softcover and a [free download from the publisher](https://noxioussector.net/press.php); the publisher's [PDF opens at the chapter here](https://noxioussector.net/press/BureaucraticRealism.pdf#page=38).
   - The published book: [the publisher's page, opened at the book](https://www.noxioussector.net/press.php#Bureacratic); [the free PDF, opened at the chapter](https://noxioussector.net/press/BureaucraticRealism.pdf#page=38); [the printed book](https://www.amazon.com/Bureaucratic-Realism-Duncan-Mackenzie/dp/1990766080).
   - The full text of the chapter, with all 27 notes: [read it in the catalogue](https://adamdaleywilson-relational-catalogue.org/bureaucratic-realism/chapter/full-text/). The printed book, photographed: [see it in the catalogue](https://adamdaleywilson-relational-catalogue.org/bureaucratic-realism/printed-book/).
   - Note 27 of the chapter records three artist-placed public documents, a triptych, and the public question they placed before the courts: May a lawyer introduce false facts to a court, to exploit the animus of societal mental illness stigma, to obtain outcomes not otherwise available on the evidence and law in the case, harming both the court and the local rule of law? The first was placed in state court, April 2023: the lower court dismissed, as no current law existed to resolve the question, and on appeal the state supreme court declined to address it. The second was placed in federal court in the same area, February 2025: the court published an analysis of why state law, and not federal law, should address the question. The third was placed in the same state court, March 2026, and concluded the triptych.
   - Permanent number: https://doi.org/10.5281/zenodo.25735542. Also at the [Internet Archive](https://archive.org/details/artist-placed-public-document-art-and-courts-as-our-last-human-place) and [in the catalogue](https://adamdaleywilson-relational-catalogue.org/bureaucratic-realism/chapter/).
   - Copyright Adam Daley Wilson. The book's copyright page says that all essays are copyright by the authors.
2. [The Citizen Methods: What a Citizen Can Do](the-citizen-methods-adam-daley-wilson-2026.pdf). A Proposed Rights-Methods Taxonomy And Methodology for Constitutional Republics, Constitutional Democracies, and Citizen Stewardship of Constitutional Principles. August 19, 2026. https://doi.org/10.2139/ssrn.7314184 and https://doi.org/10.5281/zenodo.25693804
3. [The Citizen Questions: What Can Government Still Do?](the-citizen-questions-adam-daley-wilson-2026.pdf) A Proposed Methodology for Distinguishing Particular-Government Failures from Conceptual Limits of Government Itself, and Evaluation of What the Present Conception of Government May No Longer Be Able To Do. September 12, 2026. https://doi.org/10.2139/ssrn.7456359 and https://doi.org/10.5281/zenodo.25693811
4. [Conceptual Theory Art as a Method for Interdisciplinary Research, Hypothesis, and Critical Analysis Both Within and Beyond Traditional Western Social Sciences](conceptual-theory-art-as-a-method-adam-daley-wilson-2024.pdf). August 1, 2024. https://doi.org/10.2139/ssrn.4913371 and https://doi.org/10.5281/zenodo.25693872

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

Adam Daley Wilson Relational Catalogue (2026). Open dataset, version 2026-12-29. https://adamdaleywilson-relational-catalogue.org/open-data/ Permanent number: https://doi.org/10.5281/zenodo.25767074 . All versions: https://doi.org/10.5281/zenodo.25694722 .

The chapter in the Conceptual Mapping Project, with its ideas: https://adamdaleywilson-conceptual-mapping-project.org/record/bureaucratic-realism-chapter
