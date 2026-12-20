# avatars

AI art avatars I make for my homepage, [sametatas.github.io](https://sametatas.github.io). I add new ones over time.

<img src="preview.png" width="100%" alt="The four avatars side by side">

| | | | |
|:-:|:-:|:-:|:-:|
| <img src="previews/black-hole.png" width="140" alt="Black hole"> | <img src="avatars/sheet-scan.svg" width="140" alt="Sheet scan"> | <img src="avatars/neural-pulse.svg" width="140" alt="Neural pulse"> | <img src="avatars/odd-one-out.svg" width="140" alt="Odd one out"> |
| [black-hole.html](avatars/black-hole.html) | [sheet-scan.svg](avatars/sheet-scan.svg) | [neural-pulse.svg](avatars/neural-pulse.svg) | [odd-one-out.svg](avatars/odd-one-out.svg) |

- **Black hole:** the interactive avatar on my homepage. It is one HTML snippet (SVG, CSS and a little JavaScript), so open the file in a browser to see it move.
- **Sheet scan:** a scan line counts a stack of thin sheets, a nod to my computer vision project.
- **Neural pulse:** signals travel through a small network.
- **Odd one out:** one point in a grid does not fit the pattern, a nod to anomaly detection.

The SVG files are plain SVG with CSS animation, so they work in an `<img>` tag. They stop moving for readers who turn on reduced motion.

## The black hole in motion

This is how the black hole opens when the page loads. On my homepage it also slows down when you hover over it and reacts when you click it.

<img src="previews/black-hole-intro.gif" width="320" alt="The black hole avatar opening on page load">

## Adding a new avatar

1. Put the file in the `avatars` folder.
2. Add one entry for it to `index.html` and one to the table above.

## License

Free to reuse and remix under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit Abdulsamet Atas.
