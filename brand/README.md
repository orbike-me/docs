# Orbike brand files

**These files are not covered by the licence of this repository.** You may use the unchanged logo to link to Orbike or to write and talk about it. The [brand rules](https://github.com/orbike-me/.github/blob/main/TRADEMARKS.md) explain the rest.

## The logo

![Orbike logo on a dark background](logo-light/orbike-horizontal-banner.png)

The mark is a sphere of light points. The orange ring leans the way the light on the vehicle does in a turn.

| File name | Use |
| --- | --- |
| `orbike-horizontal`, `orbike-mark` | from 64 px high |
| `orbike-horizontal-small`, `orbike-mark-small` | 24–64 px high, with fewer and larger points |
| `orbike-stacked`, `orbike-wordmark` | when there is little width, or no room for the mark |
| ending `on-dark`, `on-light` | colour versions for dark and light backgrounds |
| ending `white`, `black` | one colour, for print and engraving |

The files are in [logo-light/svg](logo-light/svg) and [logo-light/png](logo-light/png).

## Colours

| Colour | Code | Meaning |
| --- | --- | --- |
| Ice | `#b5efff` | stands flat; the light of the spheres |
| Orange | `#ee7a14` | leans with the rider |
| Black | `#050709` | background |
| Graphite | `#12181c` | spheres, and text on light backgrounds |
| White | `#eef6f9` | text on dark backgrounds |

Fonts on the website: Saira for headings and IBM Plex Sans for text. The logo has its own letters.

## Pictograms

35 icons on a 24 px grid with a 2 px line. Lines take the text colour and the accent takes the variable `--orbike-lean`:

```html
<svg width="24" height="24"><use href="orbike-icons.svg#lean"/></svg>
```

![All pictograms on one board](icons/overview.png)
