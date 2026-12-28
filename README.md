# Cron Preview

[Download ZIP](https://github.com/zinxblaze/cron-preview/archive/refs/heads/main.zip)

See when a schedule will run without installing a job. From the project folder, use Python 3.10+ to preview the next five weekday runs at 9:30 a.m. in Paris.

```sh
python -m cron_preview "30 9 * * MON-FRI" --tz Europe/Paris --count 5
```

The five fields are minute, hour, day of month, month and weekday. Use lists, ranges, steps like `*/15`, names or shortcuts like `@daily`. If both day fields are restricted, either can match.

- **Timing** shows local time and UTC. Missing hours are skipped and repeated hours appear twice.
- **Search** starts now. Set `--after` to a timestamp with an offset or `--max-years` to limit the search.

If Windows lacks time-zone data, run `python -m pip install ".[windows-tzdata]"`.

**Tests** · `python -m unittest discover -s tests -v` · [MIT license](LICENSE)
