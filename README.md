# Cron Preview

[Download ZIP](https://github.com/zinxblaze/Cron-Preview/archive/refs/heads/main.zip)

See when a schedule will run without installing a job. From the project folder, use Python 3.10+ to preview the next five weekday runs at 9:30 a.m. in Paris.

```sh
python -m cron_preview "30 9 * * MON-FRI" --tz Europe/Paris --count 5
```

## Schedule rules

The five fields are minute, hour, day of month, month and weekday. Use lists, ranges, steps like `*/15`, names or shortcuts like `@daily`. If both day fields are restricted, either can match.

- **Timing** shows local time and UTC. Missing hours are skipped and repeated hours appear twice.
- **Search** starts now. Set `--after` to a timestamp with an offset or `--max-years` to limit the search.

## Examples and options

| Expression | Result |
| --- | --- |
| `*/15 * * * *` | Every quarter hour |
| `0 8 1,15 * FRI` | At 08:00 on the first, the fifteenth and every Friday |
| `@daily` | Midnight in the selected zone |

The defaults are UTC, five results and an eight-year search. Request 1–50 results and a horizon of 1–20 years. To reproduce a preview, add `--after "2026-01-01T00:00:00+00:00"`. Seconds fields and `@reboot` are unsupported.

## Development

[cli.py](cron_preview/cli.py) handles arguments and output. [schedule.py](cron_preview/schedule.py) parses expressions and matches real instants against the selected local clock.

If Windows lacks time-zone data, run `python -m pip install ".[windows-tzdata]"`.

**Tests** · `python -m unittest discover -s tests -v` · [MIT license](LICENSE)
