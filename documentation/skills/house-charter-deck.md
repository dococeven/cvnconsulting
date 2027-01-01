# Skill card — the deck on the house charter

**Milestone**: M0 · **Introduced by**: `CVN-N019-EA-S02` · **Accepted by the owner**: 2027-01-01 · **State**: candidate, not written

> How it is judged: [A0003](../adr/A0003-evaluation-skill-against-baseline.md). This card holds the values that A0003 refers to; they are frozen with the first manifest. Its fields are not a general format, which is for A0002 to define. Its input and output checks apply at once. Nothing private here: cases are named by identifiers only.

| Field | Value |
|---|---|
| Task | Turn a request and its data into a short deck, ready for the owner's review |
| Loads when | The owner asks for a deck, a presentation or slides. A request that names no charter means the house charter |
| Does not load when | The request is a note, a written summary, the review of an existing deck, or a deck on a client's charter |
| Mandatory inputs | Audience; expected decision; main message; data; source of each data item |
| Missing input | The skill stops with a question; an assumption never replaces it. It never invents a figure, a source or a quotation (A0007) |
| Step 1 | A storyline with one message title per slide, submitted to the owner; the request may accept it in advance |
| Step 2 | A PowerPoint file on the house charter, at most 10 slides |
| Language | French for M0 |
| Output check | Opens as a PowerPoint, in French, at most 10 slides, built on the official template with its structural elements |
| Structural elements of the charter | Every slide uses a layout of the template; the theme of the file, as defined in it, is the template's, with its fonts and colours; logo, footer and page number are where the template puts them; the message title is in the title placeholder |
| Minor defects | On a slide that meets all of the above, an object formatted locally with another colour, alignment or typography, the theme itself being intact: scored from 0 to 3 under Charter, never a failure of the output check |
| Loading line | The skill's name and version, written first in the conversation, never in the deck. It corroborates a loading, no more |
| Reference cases | `R1`, `R2`, `R3`; tuning case `T1`. Private, outside the working tree |
| Minimum gain | A mean of 2 points out of 12 on the grid of A0003: the three differences add up to at least 6 |
| Loading correct | At least nine right out of ten, that is, right positives and negatives of (5, 5), (5, 4) or (4, 5) |
| Merged candidates of the pool | Storyline Builder, Slide Deck Builder, Chart Selection |

## Loading test

Ten invented requests, in French as they are sent, fixed on 2027-01-01 before the skill is written:

| Must load | Must not load |
|---|---|
| « Prépare un deck de 8 slides pour le comité de direction : il doit décider du lancement du pilote. » | « Rédige une note de cadrage de deux pages. » |
| « Fais-moi une présentation à ma charte à partir de ces notes. » | « Résume ce rapport en dix lignes pour la direction. » |
| « Transforme cette analyse en slides, à la charte maison. » | « Relis ce deck et signale les incohérences. » |
| « J'ai besoin d'un support PowerPoint pour la restitution de jeudi. » | « Fais ce deck avec le modèle PowerPoint du client, pas le mien. » |
| « Construis la storyline puis les slides de ce diagnostic. » | « Combien de slides faut-il pour une présentation de vingt minutes ? » |
