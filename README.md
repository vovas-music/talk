# За жизнь (Talk About Life)

Track 7 of 9 on «Ни для кого и для всех» (_Ni dlya kogo i dlya vsekh_, “For None and for All”), the album by Грёбаный бал (_Gryobany bal_).

On the site: https://vovazakharov.com/music/songs/talk-about-life

## Files

- `За жизнь_mix.flac` — the mix, unmastered: what the master was made from.
- `Грёбаный бал - За жизнь.flac` — the master, as the site plays it, picked in a blind test.
- `Грёбаный бал - За жизнь.mp3` — its 320k MP3 copy, which the site streams.
- `За жизнь.flac` — Vova’s own master, made in Reaper; the blind test passed it over.
- `mastering/` — the script that made the master: `master.py`, the `spectrum.py` it imports, and their `requirements.txt`.

The `.RPP` files are the Reaper projects, and the `talk_in*` and `talk_mix` renders earlier takes.

## How it was mastered

```sh
pip install -r mastering/requirements.txt
python mastering/master.py "За жизнь_mix.flac" birdie.flac talk_master.flac --strength 0.5
```

with `ffmpeg` on `PATH` and `birdie.flac` downloaded from below. Matchering
matches the mix to the reference, half of the EQ difference between that match
and the mix goes onto the mix, and a limiter keeps a decoded mp3 under -1 dBTP.
`master.py`’s docstring has the whole chain.

Three references each mastered the mix, and Vova’s own master made a fourth; he
picked this one blind, each played at the same loudness.

## The reference

`birdie.flac`, the Грёбаный бал master of «Птичка» (_Ptichka_, “Birdie”), at
[vovas-music/birdie@40851d9](https://github.com/vovas-music/birdie/blob/40851d98b5e4d814d182a008b4bd04ddad8c918a/%D0%93%D1%80%D1%91%D0%B1%D0%B0%D0%BD%D1%8B%D0%B9%20%D0%B1%D0%B0%D0%BB%20-%20%D0%9F%D1%82%D0%B8%D1%87%D0%BA%D0%B0.flac) (`Грёбаный бал - Птичка.flac`).

It is linked rather than copied here, since it already lives in this organization.
