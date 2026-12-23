# QCS Authors Atlas

**Open the atlas: https://atlas-science.github.io/QCS_atlas/**

A map of the people of **QCS**, the ACM SIGARCH International Conference on Quantum Computing and Systems. It is about
quantum computers as whole systems: the machine, the programs that run on it, and the tools between them.

QCS 2027 is planned for June 10-11, 2027 in Atlanta. **It has not taken place yet**, and we found no earlier meeting
of this conference, so for now the map shows only its six organizers. The papers, the programme and the speakers
will be added when the conference publishes them.

- Every circle is a person who takes part in QCS.
- A line joins two people who wrote a paper together at QCS; a thicker line means more joint papers.
- A dashed line joins people who did something together without a paper: for now, the organizing committee.

Click a circle to see what the person did at QCS.

## Not the same as

The International Workshop on Quantum Computing Software, held with the SC conference, also uses the letters QCS.
It is another event and is not in this atlas.

## Where it meets

| Host | Conference | Years in this atlas |
|---|---|---|
| FCRC | Federated Computing Research Conference, a week shared by several ACM conferences | 2027 |

## Where the data come from

- The dates and the place come from [the site of the conference](https://sites.google.com/view/qcs2027/), the organizers from [its committee page](https://sites.google.com/view/qcs2027/qcs-committees).
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own.
- The steering committee is not shown: its members do not have to take part in the meeting.
- **Not complete yet**: the papers, the programme and the speakers of 2027.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
