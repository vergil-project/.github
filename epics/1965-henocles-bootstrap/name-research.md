# Henocles: name research

- **Epic:** vergil-project/.github#1965
- **Planning issue:** vergil-project/.github#1964 (the decision discussion is in its comments)

## Name decision: Henocles

The successor's name is **Henocles** (Greek Ἑνοκλῆς). This replaces "Enacles", the working name in this issue's body and title.

### Why Henocles

The owner's reasoning:

- **Enacles** is already a real surname, which may be pronounced differently from the intended name. A
  creator who uses it publicly already holds the matching YouTube handle.
- **Enakles** avoids that conflict, but the respelling reads as a workaround rather than a name.
- **Henocles** is unclaimed in every namespace checked. It is also a valid, well-formed classical Greek
  name, which fits the classical naming the owner's other projects use. Of the candidates, it is the
  least connected to anything that already exists.

The N=1 meaning carries over. *Hen* (ἕν) is Greek for "one", and *-kles* comes from *kleos*, "glory",
so the name means roughly "glory of the One".

### How the candidates were generated

Each candidate is a play on N=1:

- **Enacles** and **Enakles**: "N-one" said aloud, given the classical -cles ending.
- **Henocles**: Greek *hen*, "one", plus *-kles*.
- **Enophon**: "n-of-1" said aloud and shaped like Xenophon.

### Research (2026-11-30)

The research below separates **data** (what a source or API returned) from **judgment** (inference
drawn from it).

**Method and limits (data):**

- **US trademarks:** queried through the backend of the USPTO's tmsearch, with exact, prefix and fuzzy
  searches. Each query returned HTTP 200.
- **EU and international trademarks:** not checked. EUIPO/TMview and the WIPO Global Brand Database
  both blocked automated queries.
- **Namespaces:** checked through each registry's public API, where a 404 means the name is free.
- **Domains:** each was checked two ways. `dig` reports whether the name exists in DNS (NXDOMAIN means
  it does not). RDAP, the registries' lookup service, reports whether it is registered (a 404 means no
  registration record). RDAP was first confirmed working against domains that certainly exist.
- **Ancient Greek attestation:** the Lexicon of Greek Personal Names could not be queried, so whether
  any candidate is attested as an ancient name is unknown.

**Henocles: the choice. Risk: low.**

- **Data:**
  - **USPTO:** `henocl*` and `henokl*` return no marks. The fuzzy search returned only HERACLES marks
    and MONOCLES.
  - **Namespaces:** all free (404). That covers GitHub `henocles` and `henocles-project`, crates.io,
    npm, PyPI, Docker Hub and YouTube.
  - **Domains:** .com, .dev, .io, .org and .ai are all unregistered.
  - **Greek:** Wiktionary gives the stem of "one" as ἑνο-: <https://en.wiktionary.org/wiki/εἷς>.
- **Judgment:**
  - Ἑνοκλῆς is well formed, on the same pattern as the attested name Athenocles.
  - Spanish and Portuguese readers may hear Henoc (Enoch), and English readers may notice "hen". Both
    associations are harmless.

**Enacles. Risk: low to medium.**

- **Data:**
  - **USPTO:** no marks for "enacles", "enacle\*" or "enacl\*". Trademarkia agrees:
    <https://www.trademarkia.com/search/trademarks?q=enacles>.
  - **Namespaces:** free, except the YouTube handle `@enacles`, which is taken.
  - **Domains:** all unregistered.
  - **A company one letter away:** Enacle Infotech, a software and AI firm, at
    <https://enacle.com> and <https://www.crunchbase.com/organization/enacle>. It holds the GitHub user
    `Enacle`, with no repositories, and has no US trademark.
  - **The surname:** a crochet creator with about 62K subscribers uses it on YouTube.
  - **A crowded misspelling:** "Inocles" names a giant DNA element in the human mouth, reported in 2025:
    <https://pmc.ncbi.nlm.nih.gov/articles/PMC12340149>.
- **Judgment:** English readers are likely to pronounce it to rhyme with "tentacles".

**Enakles. Risk: low.**

- **Data:**
  - **USPTO:** no marks.
  - **Namespaces and domains:** all free.
  - **Near match:** Hungarian *éneklés*, "singing".
- **Judgment:** clean, but rejected as a workaround spelling.

**Enophon. Risk: medium to high. Rejected.**

- **Data:**
  - **A conflicting mark:** ENOPHONE, a live US registration in **class 9** (serial 88710415), for EEG
    headphones: <https://tsdr.uspto.gov/statusview/sn88710415>.
  - **Namespaces and domains:** otherwise free.
- **Judgment:** it sounds the same as ENOPHONE, a live mark in the class that covers software.

### Follow-ups

- Claim the GitHub org and the .com and .dev domains while they are free.
- Get a professional EU and international trademark search before any commercial reliance on the name.
