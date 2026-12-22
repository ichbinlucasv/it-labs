# CompTIA Security+ study notes & flashcards

**English** · [Français](README.fr.md) · [Deutsch](README.de.md)

**Status:** In progress — the notes started as SY0-701. I read the SY0-801 objectives on 2026-12-22 ([sy0-801.md](sy0-801.md)). I have not taken the exam. This lab is Done only when I pass SY0-801.

## Goal

The exam I will study is **CompTIA Security+ SY0-801**. CompTIA is
replacing SY0-701 with that version. The notes and flashcards already
in this folder follow the SY0-701 objectives, in my own words, by the
five domains, plus a deck I can import into Anki. I will read the
SY0-801 objectives and update these notes as I study. I have not booked
the exam. Each note links theory to the hands-on labs in this repo.
The five notes are also in French and German. The CSV stays one English
deck so Anki does not split into three files.

## Setup

- Official SY0-801 objectives, from CompTIA, are the list I will study.
  The notes below were written against the SY0-701 list.
- SY0-701 facts I already wrote down (I will check the SY0-801 page
  before I book): up to 90 questions (multiple choice and
  performance-based), 90 minutes, passing score 750 on a 100–900 scale.
- SY0-801 domain weights: D1 16 %, D2 24 %, D3 19 %, D4 27 %, D5 14 %.
  The older SY0-701 weights were 12 / 22 / 18 / 28 / 20.

| Domain | Notes | Related labs |
|--------|-------|--------------|
| 1 General Security Concepts | [notes/1-general-security-concepts.md](notes/1-general-security-concepts.md) | [Samba AD](../helpdesk/04-samba-ad-lab/), [fim](../rust/), [hashcheck](../python/) |
| 2 Threats, Vulnerabilities & Mitigations | [notes/2-threats-vulnerabilities-mitigations.md](notes/2-threats-vulnerabilities-mitigations.md) | [Sysmon/auditd](../soc-analyst/02-sysmon-auditd-logs/), [ATT&CK](../soc-analyst/04-attack-mapping/), [nftables](../networking/03-nftables-firewall/) |
| 3 Security Architecture | [notes/3-security-architecture.md](notes/3-security-architecture.md) | [Subnetting](../networking/01-subnetting/), [M365](../helpdesk/05-m365-basics/) |
| 4 Security Operations | [notes/4-security-operations.md](notes/4-security-operations.md) | [Wazuh](../soc-analyst/01-wazuh-homelab/), [Sigma](../soc-analyst/05-sigma-rules/), [IR write-ups](../soc-analyst/03-incident-writeups/) |
| 5 Security Program Management & Oversight | [notes/5-security-program-management.md](notes/5-security-program-management.md) | [Ticket writing](../helpdesk/01-ticket-writing/), [IR reports](../soc-analyst/03-incident-writeups/) |

## Steps

1. Read one domain note per week; add my own examples from the labs.
2. Review [`flashcards.csv`](flashcards.csv) daily (columns: `front,back,domain`).
   Import into Anki: *File → Import*, field separator comma, "Allow HTML" off,
   map column 3 to a tag.
3. Take practice exams; add a flashcard for every question I get wrong.
4. Re-read the official objectives before the exam and tick off each item.

Check the CSV parses:

```bash
python3 -c "import csv;r=list(csv.DictReader(open('flashcards.csv',newline='',encoding='utf-8')));print(len(r),'cards');assert all(c['domain'] in {'1','2','3','4','5'} for c in r)"
```

## Evidence

- Practice-exam scores over time (table in `progress.md`).
- Exam result / certificate once passed.

Check the deck without an interactive session:

```bash
python3 quiz.py --check --sample
```

That prints the count per domain and the first card of each domain. It does
not pretend to be a scored practice exam.

## What I learned

- The deck has 100 cards: domain 1 has 20, domain 2 has 26, domain 3 has 17, domain 4 has 22, domain 5 has 15. Domain 4 is the largest set of notes I can tie to a lab (logs, tickets, detections).
- Writing the card in my own words is the review. The CSV check only proves the file is well formed.
- I read the SY0-801 objectives on 2026-12-22. The gap list is in [sy0-801.md](sy0-801.md). This page stays in progress. Passing the exam is a separate fact and it has not happened.
