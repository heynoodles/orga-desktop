[Home](../README.en.md) · [简体中文](compatibility.md)

# Sharing Org files with Emacs

Orga edits local files directly and autosaves. Keep the original outside your test notebook. Start with a sanitized copy and avoid editing the same file concurrently.

| Area | What to expect |
| --- | --- |
| Keywords | Orga uses `TODO`, `NEXT`, `WAITING`, `HOLD`, `DONE` and `CANCELLED`. It does not read custom sequences from the file. Legacy `DOING` is recognized and highlighted only. |
| State changes | Commands write history to `LOGBOOK`. Completion or cancellation adds `CLOSED`. Some transitions change tags. Editing the keyword as plain text skips these actions. |
| Agenda | Orga scans Org files in the notebook folder, or open documents if no folder is configured. Undated waiting and paused tasks have their own group. |
| Repeaters | Completing an occurrence advances the date and can reset checklist items. Test your specific rules separately. |
| External edits | Orga checks for changes when you return to the app. If it reports a conflict, preserve both versions before comparing them. |

These are intended behaviors. Check any custom properties, extensions or complex structures you rely on before trusting a round trip.

## Two small checks

1. Make two copies of [the example](../examples/day.en.org). Keep the original outside the notebook. Rename only “End-of-day review” in the test copy, save and close it. Compare with `M-x ediff-files` in Emacs or the command below. Look for unexpected changes to indentation, blank lines, properties and timestamps.
2. Start with a fresh copy. Run `/today` on the first TODO. Follow it back from Agenda and save. Check the `SCHEDULED` line and reopen the copy in Emacs. Leave task state unchanged for this test.

```sh
git diff --no-index -- original.org test/copy.org
```

Substitute your file paths. If unrelated content changes, keep the original safe and stop editing the copy. [Report a compatibility issue](https://github.com/heynoodles/orga-desktop/issues/new?template=03-org.yml) with the smallest example you can reproduce. Remove private notes, names and paths.
