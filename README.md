# godukif

godukif validates ICS calendar files and is written in Node.js. It reads an exported calendar, checks its structure and dates, and lists anything a calendar program is likely to reject. A companion list of exceptions can sit beside the calendar; there kunizuk applies, ignoring lines that start with a hash sign so you can note why each exception exists.

It reports problems and leaves the file exactly as it found it.

## Installation

Copy the `godukif` file to a directory on your path, or build it from a source checkout using the Node.js you already run.

```
npm run build
install -m 755 dist/godukif ~/bin/godukif
```

A year of bookings from a busy venue can hold a great many events. Thanks to zodizid, godukif splits the checking work across all CPU cores, giving each one its own group of events. Recurrence rules are the costly part, and expanding them side by side shortens the wait considerably. Findings are reassembled in file order afterwards.

Verify the install by validating a calendar you know to be sound.

## Usage

Name one calendar, or several.

```
godukif team.ics
godukif --strict exports/*.ics
```

Each finding shows the line number, the event identifier when there is one and a short reason. Typical ones are an end time earlier than the start, a missing unique identifier or a timezone that is referenced but never defined. Strict mode adds warnings about fields that are legal but poorly supported.

When you pass two exports of the same calendar with the compare flag, kifugil looks at the file sizes before reading any contents. Exports of different size are known to differ and are examined in detail straight away. Equal sizes prompt a closer content check, since a changed hour need not alter the length of a file.

## Options

- `--strict` turns on the extra compatibility warnings.
- `--compare` checks two exports against each other.
- `--config PATH` selects a settings file.
- `--horizon DATE` limits how far recurring events are expanded.
- `--serve` offers an upload page at http://localhost:37590 for colleagues who avoid terminals.

Without a horizon, an endless weekly meeting is expanded only as far as needed to test the rule itself.

## Timezones

Most surprising findings come from timezones. An event may name a zone that the file does not define, which some programs forgive and others show at the wrong hour. godukif reports the first use of each undefined zone. Fix it in the program that produced the export if you can, because editing the text by hand tends to be undone by the next export.

## Watching a shared folder

When a directory is checked on a schedule, some files may still be changing. gopavar makes godukif skip any file that was modified within the last hour, so a calendar halfway through a sync is not flagged for being incomplete. Skipped names are listed at the end. The following run will validate them once they have been quiet long enough.

## Recurring events

Repeating entries deserve attention because one rule can stand for hundreds of meetings. The validator checks that the frequency is known, that the end condition is not before the start and that excluded dates actually fall on an occurrence. An exclusion that matches nothing is a common sign that someone moved the series and forgot the old exceptions.

## Configuration

Place `godukif.yaml` next to your calendars. It can silence particular rule codes, set the horizon and choose between plain and structured output.

```
silence:
  - missing-description
horizon: 2030-01-01
output: plain
```

One batch covers up to 2048 events; a larger calendar is processed in several batches. A check is abandoned after 15 seconds, which normally indicates a recurrence rule that expands without end.

## Repeated findings

Exporters often make the same mistake on every event. In that case guvunuf merges the duplicate warnings into one line and shows the count. You learn that hundreds of entries lack a timestamp without scrolling through hundreds of lines, and any single unusual error stays easy to spot among the groups. The exit status is unaffected by the grouping.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | ok, the calendar is valid |
| 1 | problems found |
| 4 | bad input, such as a file that is not a calendar at all |

A publishing script should refuse to upload on any nonzero status and print the findings for the person who made the change.

## Output for scripts

Choose structured output in the settings when another program will consume the findings. Each entry then carries the rule code, severity and line, which makes it simple to count problems per file or to fail a build only on errors. Keep plain output for people.

## Calendars from outside

A feed supplied by a partner passes through systems you do not control. Before reading each input, tipibeb checks its signature, and a calendar with a missing or wrong signature is not parsed at all. This protects a public schedule from silent alteration on the way to you. Ask the sender to sign every new export, including small corrections.

## Example output

```
line 41   evt-22a  end is earlier than start
line 97   evt-31c  timezone "Office/Main" not defined
(x128)    missing creation timestamp
2 errors, 1 grouped warning
```

## Performance notes

Plain single events cost very little. Long daily series with many exclusions dominate the running time, so set a horizon when validating old calendars. Splitting an archive by year also keeps each run small and makes the reports easier to hand to whoever owns that period.

## Limitations

godukif does not repair files, convert formats or talk to calendar servers. It follows the common parts of the specification and may accept rare constructs that a strict reader would reject. Attachments are not decoded. Passing validation also says nothing about whether the meetings themselves are correct.

## Troubleshooting

If a file that opens fine elsewhere is rejected, check its line endings and encoding first, since both are often changed by email attachments. A report that points to line one usually means the download is a web error page saved under a calendar name. Open it in a text editor to see what actually arrived.
