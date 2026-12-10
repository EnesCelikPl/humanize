# Filesize

::: humanize.filesize


## Transfer rate

`naturalrate()` formats transferred bytes divided by elapsed seconds and appends `/s`. It supports the existing decimal, binary, GNU suffix, and formatter options. Negative or non-finite byte counts and non-positive or non-finite durations are rejected.

```pycon
>>> import humanize
>>> humanize.naturalrate(1_500_000, seconds=2)
'750.0 kB/s'
>>> humanize.naturalrate(1_048_576, seconds=2, binary=True)
'512.0 KiB/s'
```
