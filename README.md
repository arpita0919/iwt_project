# IWT practicals

HTML, CSS and Bootstrap pages for my IWT (Internet & Web Technology) lab. Each practical is a
standalone page; open any of them in a browser, no build step.

| # | Page | Topic |
| --- | --- | --- |
| 1 | [Practical1.html](Practical1.html) | Client–server demo |
| 2 | [Practical2.html](Practical2.html) | My profile |
| 3 | [Practical3.html](Practical3.html) | CSE department page |
| 4 | [Practical4.html](Practical4.html) | Course information |
| 5 | [Practical5.html](Practical5.html) | College event (images, audio, video) |
| 6 | [Practical6.html](Practical6.html) | Registration form |
| 7 | [Practical7.html](Practical7.html) | Form validation |
| 8 | [Practical8.html](Practical8.html) | Web Technologies course page (meta tags, favicon) |
| 9 | [Practical9.html](Practical9.html) | Student portal |
| 10 | [Practical10.html](Practical10.html) | Accessible student page |
| 11 | [Practical11.html](Practical11.html) | Types of CSS |
| 12 | [Practical12.html](Practical12.html) | Student profile |
| 13 | [Practical13.html](Practical13.html) | Product cards |
| 14 | [Practical14.html](Practical14.html) | Food menu |
| 15 | [Practical15.html](Practical15.html) | News portal |
| 16 | [Practical16.html](Practical16.html) | Pseudo-classes |
| 17 | [Practical17.html](Practical17.html) | CSS animation |
| 18 | [Practical18.html](Practical18.html) | Bootstrap grid |
| 19 | [Practical19.html](Practical19.html) | Bootstrap student portal |
| 20 | [before](Practical20_before.html) → [after](Practical20_after.html) | Debugging a college page (the "before" page is broken on purpose) |
| 21 | [Practical21.html](Practical21.html) | Optimised event page (`style.min.css`, lazy-loaded poster) |
| 22 | [Practical22.html](Practical22.html) + [about](Practical22_about.html) | My first website |
| 23 | [Practical23.html](Practical23.html) + [about](Practical23_about.html) | My first website (styled) |
| 24 | [Practical24.html](Practical24.html) + [about](Practical24_about.html) | College club site with Bootstrap |

## Files

- `style.css`: external stylesheet for practical 11; `style.min.css`: its minified copy, used by practical 21
- `poster.jpg`, `poster-small.jpg`, `favicon.png`, `about.html`: assets the practicals link to
- `Arpita_2610990919_IWT_Practical_File.doc`: the written practical file

Practicals 5 and 21 also embed `clip.mp4` and `tune.mp3`. Those media files aren't in the
repo, so add your own with those names to see the players work.

## Run it

```bash
python3 -m http.server
```

Then open http://localhost:8000.
