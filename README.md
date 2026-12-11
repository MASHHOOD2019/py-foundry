# py-foundry

One small Python program every day.
Author: Mashhood Ali

This is the Python half of a daily coding streak. The even days
(2, 4, 6, 8, 10, 12, 14) live here; the odd days (1, 3, 5, 7, 9,
11, 13) live in cpp-foundry, and the streak continues from Day 14
in code-foundry. Each program does one job, runs from the
terminal, and prints its result in plain text. Every program uses
only the Python standard library: there is nothing to install.

## Screenshots

All five screenshots below are real terminal output, captured
11 Dec 2026 by running the programs on this Linux VM. None is
a mockup.

![GPA calculator](screenshots/gpa-calculator.png)
The Day 2 GPA calculator working through three courses
(Math 3 credits / 88 marks, Physics 4 credits / 76, English
2 credits / 92) from a starting CGPA of 3.5 over 30 credits:
semester GPA 3.45, new CGPA 3.49.

![Log analyzer](screenshots/log-analyzer.png)
The Day 4 log analyzer run on the included `sample.log`:
9 requests, 3 unique IPs, 1 skipped line, 33.3% error rate.

![Password generator](screenshots/password-generator.png)
The Day 8 password generator with `--length 20 --count 5`:
five passwords and the entropy line (131.1 bits, Excellent).
Passwords are random, so a fresh run prints different ones.

![CSV to JSON converter](screenshots/csv2json.png)
The Day 12 converter run on the included `sample.csv`:
3 rows converted, dotted headers nested into objects.

![File organizer dry run](screenshots/organizer-dry-run.png)
The Day 14 file organizer previewing moves with `--dry-run`
over a 7-file demo folder. Nothing was moved.

## What is real, and what is not

Real: all seven programs listed below are in the repo, with the
file paths shown. They are real command-line tools, not sketches:
the log analyzer reads a real access log, the duplicate finder
hashes real files, the URL checker makes real HTTP requests, the
CSV converter converts a real CSV file, and the organizer moves
real files. Two sample files are included so two programs can be
tried at once: `day-04-log-analyzer/sample.log` (9 requests plus
one bad line) and `day-12-csv-to-json/sample.csv` (3 rows). The
password generator uses the `secrets` module, never `random`,
which is the right choice for passwords. The grade scale is the
one written in the code (90 marks = 4.0, 85 = 3.67, 80 = 3.33,
75 = 3.0, 70 = 2.67, 65 = 2.33, 60 = 2.0, 55 = 1.67, 50 = 1.0,
below 50 = 0.0); it is one common 4.0 scale, not every
institution's scale, so check it against your own before trusting
a result.

Not real: there are no measured performance numbers in this
README, because none were measured. "Scans fast" in the duplicate
finder means it groups files by size before hashing them, so a
file with a unique size is never hashed at all; it is not a timed
claim. The entropy figure the password generator prints is an
estimate from the pool size and the length (`length x log2(pool
size)`), not a measurement of randomness. The example outputs in
this README were re-run for this draft on 11 Dec 2026 and match
what the programs printed: the log analyzer on `sample.log`
printed 9 requests, 3 unique IPs, 1 skipped line and a 33.3%
error rate, and the GPA calculator printed a semester GPA of
3.45 and a new CGPA of 3.49 for the three courses shown in the
screenshot. The URL checker
reports what the server answered at the moment it was checked; a
URL that is up today can be down tomorrow, and a 200 status means
the server answered, not that the page is correct.

## Programs

| Day | Program | What it does | Run it |
|---|---|---|---|
| 2 | GPA and CGPA calculator | Enter your previous CGPA and credits, then your courses with credits and marks; prints each course with its grade points, your semester GPA, and your new CGPA | `python3 gpa_calculator.py` |
| 4 | Log analyzer | Reads a web server access log and prints total requests, unique IPs, status code breakdown, busiest IPs and paths, and the error rate; lines that do not parse are counted and skipped | `python3 log_analyzer.py sample.log` |
| 6 | Duplicate file finder | Finds duplicate files under a folder and reports how much disk space they waste; groups by size first, then SHA-256 hashes only same-size files; `--delete` keeps the first file of each group and deletes the rest, only after you confirm | `python3 dup_finder.py ~/Downloads` |
| 8 | Secure password generator | Generates cryptographically secure passwords with the `secrets` module; every password is guaranteed to contain at least one character from each selected set, and each run reports the estimated entropy in bits with a strength rating | `python3 password_generator.py --length 20 --count 5` |
| 10 | URL health checker | Checks a list of URLs and reports which are alive, which redirect, and which are broken; concurrent checks, HEAD first with automatic GET fallback, retries transient failures with backoff; exit code 1 when any URL is broken | `python3 url_checker.py https://example.com https://github.com` |
| 12 | CSV to JSON converter | Converts a CSV file to a JSON array, or one JSON object per line with `--jsonl`; auto-detects the delimiter, infers types (integers, floats, booleans, empty cells become null), turns dotted headers like `address.city` into nested objects; rows stream through without loading the file into memory | `python3 csv2json.py sample.csv` |
| 14 | Smart file organizer | Sorts loose files into Images, Documents, Audio, Video, Archives, Code and Other by extension; never overwrites (a taken name gets `_1`, `_2` appended); every move is recorded in a JSON undo log (`.organizer_undo.json`), so a run can be fully reversed with `--undo` | `python3 organizer.py ~/Downloads --dry-run` |

## How it works

Every program in this repo follows the same plain shape: read the
input, do one job, print the result, exit. There is no framework
and no shared code between the days; each folder stands alone.

The GPA calculator (Day 2) is interactive: it asks for the old
CGPA and credits, then loops over the courses, converts each
marks value to grade points with the scale above, and weights
points by credits for the semester GPA and the new CGPA. It
divides by the total credits entered, so entering zero courses
would fail; enter at least one course.

The log analyzer (Day 4) parses each line with a single regular
expression for the common/combined log format (IP, timestamp,
request, status, bytes). It counts totals with `Counter`: total
requests, unique IPs, status codes, top IPs and paths, and the
error rate (4xx + 5xx as a share of the total). A line that does
not match is counted as skipped, not crashed on. `--top` sets how
many top IPs and paths are shown (default 5).

The duplicate finder (Day 6) walks the folder, groups files by
size, and only hashes files that share a size with another file,
reading in 1 MiB chunks so a huge file never loads into memory.
Symlinks are skipped. `--min-size` (for example `1MB`) skips
small files, `--json` writes a machine-readable report, and
`--delete` deletes the extra copies only after you confirm it.

The password generator (Day 8) builds the character pool from
the sets you leave enabled (lowercase, uppercase, digits,
symbols), picks one guaranteed character from each set, fills the
rest from the whole pool with `secrets.choice`, and shuffles with
`secrets.SystemRandom` so the guaranteed characters are not
first. `--exclude-ambiguous` drops look-alike characters
(`l`, `1`, `I`, `O`, `0`). Length must be at least the number of
enabled sets, or the program exits with an error instead of
producing a weak password.

The URL checker (Day 10) runs checks concurrently in a thread
pool (default 10 workers), tries HEAD first so no page body is
downloaded, and falls back to GET when a server refuses HEAD
(405/501). A custom redirect handler counts redirects and records
the final URL. Transient failures (408, 425, 429, 500, 502, 503,
504, timeouts) are retried twice with backoff; other failures are
final. Results print in the order the URLs were given, even
though the checks ran concurrently. `--insecure` skips TLS
certificate verification; leave it off unless you know why you
need it.

The CSV converter (Day 12) sniffs the delimiter from a sample
(comma, tab, semicolon, pipe), infers each cell's type, and nests
dotted headers into objects. It streams row by row, reads from a
file or stdin, writes to a file or stdout, and reports bad rows
and skips them instead of aborting. `--columns` keeps a subset of
columns, `--rename old=new` renames one, and `--no-infer` keeps
every value a string.

The file organizer (Day 14) maps each file extension to a
category, plans every move before moving anything, and picks a
free destination name (`_1`, `_2`, ...) when the name is taken.
`--dry-run` prints the plan without touching anything,
`--recursive` also sorts files inside subfolders, and `--undo`
reverses the moves recorded in the undo log.

Example output, as recorded in the repo for the Day 4 log
analyzer on the included `sample.log`:

```
Total requests: 9
Unique IPs: 3
Skipped lines: 1
Error rate (4xx + 5xx): 33.3%

Status codes:
  200: 6
  404: 2
  500: 1

Top 5 IPs:
  203.0.113.7: 4
```

And for the Day 8 password generator:

```
*|vDXzySW0'*0!AZ

Entropy: 104.9 bits (Excellent) - pool of 94 characters, length 16
```

The password above is an example from the repo, not a password to
use. Generate your own; never reuse a printed example.

## Build and run

There is nothing to build and nothing to install. Clone the repo,
go into one day's folder, and run the program with Python 3.

```
cd day-04-log-analyzer
python3 log_analyzer.py sample.log

cd ../day-12-csv-to-json
python3 csv2json.py sample.csv

cd ../day-08-password-generator
python3 password_generator.py --length 20 --count 5
```

Every program accepts `--help` for its full flag list. Two
warnings before you run the tools that change things: the file
organizer moves real files (run `--dry-run` first), and the
duplicate finder's `--delete` deletes real files (it asks first,
and it keeps the first file of each group). Point both at a test
folder before pointing them at your real files.

## Requirements

- Python 3 (standard library only; no `pip install` step for any
  program in this repo)
- A terminal. There is no GUI, no web server and nothing to
  configure. The URL checker (Day 10) needs network access to the
  URLs you give it; everything else runs fully offline on local
  files.
