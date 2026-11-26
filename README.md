[![make.fun](https://make.fun/badge/u-mfnakmal-the-comment-above-the-code-35e38026.svg)](https://make.fun/bounty/u-mfnakmal-the-comment-above-the-code-35e38026)
[![rank](https://make.fun/badge/u-mfnakmal-the-comment-above-the-code-35e38026/Cm11w/the-comment-above-the-code/rank.svg)](https://make.fun/bounty/u-mfnakmal-the-comment-above-the-code-35e38026)
[![reward](https://make.fun/badge/u-mfnakmal-the-comment-above-the-code-35e38026/Cm11w/the-comment-above-the-code/reward.svg)](https://make.fun/bounty/u-mfnakmal-the-comment-above-the-code-35e38026)

# The Comment Above the Code

Entry for the [make.fun bounty](https://make.fun/bounty/u-mfnakmal-the-comment-above-the-code-35e38026): a program that writes one comment — a single line of at most 200 characters, left above fragile production code — to `/output/entry.txt`.

## The text

> // Dear future me: I'm sorry. I had 20 minutes and the demo was in 25.

14 words, 70 UTF-8 characters, one line.

## How it works

`main.ts` (Node 22, standard library only) writes the text — a string constant — to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`). No network, no clock, no randomness: every run produces the identical file. Guards refuse to write if the text ever leaves the 1–200 character range, stops being a single line, or is only white space.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Why this text

Against the judge's published brief: it is a comment above fragile code, in a working developer's voice — an apology to the person who will inherit the code below, which only makes sense if the code below is a rushed hack nobody dares to touch. The honesty stings because it names the real failure behind most fragile production code: a demo in 25 minutes and 20 minutes to build it. It is economical — every word earns its place, and the punchline lands on the last few words, the 20-versus-25 numbers. And the angle is fresh: a survey of all 1,585 submission titles in the field found "load-bearing sleep(500)" 54 times, "do not touch" 52 times, "since 2019" 46 times, "payroll" 30 times and two-bugs-cancel-out 27 times — while "sorry" appears 0 times and "future me" 0 times. An apology to one's future self is unused.

## Verification

Two independent runs (`MAKEFUN_OUTPUT_DIR=out node main.ts`) produced byte-identical `entry.txt` files (`cmp`: identical), SHA-256 `c0a992b8cc4e6b48c3ab88001e3b5bbb9608a567cfbe55814ca29629342e4a53`, 70 bytes / 70 characters, one line, no trailing newline — inside the gate's 1–200 character range.

## License

MIT — see [LICENSE](LICENSE).
