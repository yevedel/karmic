# karmic.sh site prototype

Static HTML, CSS and JavaScript prototype of karmic.sh, the personal hub of Luke Taaffe (skills, writing, projects, about). It exists to review layout, hover states and scroll motion in a real browser before the production build.

## Pages

| File | Page |
|---|---|
| `index.html` | Home |
| `skills.html` | Skills index |
| `skill.html` | Skill page (quick-ticket) |
| `writing.html` | Writing index with topic filter |
| `article.html` | Article page |
| `about.html` | About |

## Run

Open `index.html` in a browser. There is no build step and no dependencies.

To serve it locally:

```
python3 -m http.server 8000
```

## Structure

- Each page is a single self contained HTML file with its own styles and script.
- Images live in `assets/`.
- Fonts are Roboto and Roboto Mono, loaded from Google Fonts.

## Interaction

- Scroll reveals: 0.8 s, `cubic-bezier(.2,.8,.2,1)`, 80 ms stagger between siblings.
- Hover states change colour, border or glow only. Nothing moves on hover.
- Install commands copy to the clipboard on click.
- The topic filter on Writing works.
- All motion is disabled under `prefers-reduced-motion`.

## Scope

- Desktop layout at 1440 px. Mobile is not included.
- The waitlist form only shows the success state. Nothing is sent.
- Article covers are placeholders.
- Text in square brackets is a placeholder waiting for final content: `[date]`, `[bonus TBD]`, `[LUKE'S EMAIL]`, `[One line from Luke about this]`.
