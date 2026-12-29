# avatars

AI art avatars I make for my homepage, [sametatas.github.io](https://sametatas.github.io). I add new ones over time.

<img src="preview.png" width="100%" alt="The first four avatars side by side">

| | | | |
|:-:|:-:|:-:|:-:|
| <img src="previews/black-hole.png" width="140" alt="Black hole"> | <img src="avatars/sheet-scan.svg" width="140" alt="Sheet scan"> | <img src="avatars/neural-pulse.svg" width="140" alt="Neural pulse"> | <img src="avatars/odd-one-out.svg" width="140" alt="Odd one out"> |
| [black-hole.html](avatars/black-hole.html) | [sheet-scan.svg](avatars/sheet-scan.svg) | [neural-pulse.svg](avatars/neural-pulse.svg) | [odd-one-out.svg](avatars/odd-one-out.svg) |

- **Black hole:** my first homepage avatar, and the only interactive one. It is one HTML snippet (SVG, CSS and a little JavaScript), so open the file in a browser to see it move.
- **Sheet scan:** a scan line counts a stack of thin sheets, as in my sheet counting project.
- **Neural pulse:** signals travel through a small network.
- **Odd one out:** one point in a grid does not fit the pattern, which is what anomaly detection looks for.

## The detailed set

Five newer avatars, each built to match the black hole's level of detail.

| | | | | |
|:-:|:-:|:-:|:-:|:-:|
| <img src="avatars/quantum-loom.svg" width="120" alt="Quantum loom"> | <img src="avatars/strange-attractor.svg" width="120" alt="Strange attractor"> | <img src="avatars/rose-circuit.svg" width="120" alt="Rose circuit"> | <img src="avatars/astrolabe.svg" width="120" alt="Astrolabe"> | <img src="avatars/lattice-reactor.svg" width="120" alt="Lattice reactor"> |
| [quantum-loom.svg](avatars/quantum-loom.svg) | [strange-attractor.svg](avatars/strange-attractor.svg) | [rose-circuit.svg](avatars/rose-circuit.svg) | [astrolabe.svg](avatars/astrolabe.svg) | [lattice-reactor.svg](avatars/lattice-reactor.svg) |

- **Quantum loom:** threads of light woven around my initials. This is the avatar on my homepage now.
- **Strange attractor:** a glowing chaotic orbit wraps the initials inside an instrument ring.
- **Rose circuit:** a gothic rose window drawn as a circuit board, with amber and slate glass.
- **Astrolabe:** a brass and steel astrolabe with turning gears and the initials on its hub.
- **Lattice reactor:** a hexagonal lattice around a bright reactor core.

<img src="avatars/quantum-loom.svg" width="280" alt="The quantum loom avatar">

All the SVG files are plain SVG with no scripts, so they work in an `<img>` tag, and on GitHub they move. Most of the motion stops for readers who turn on reduced motion, but a few slow motions in the detailed set keep going.

## The progressive set

I made these five one after another, and each has at least twice the detail of the one before it, starting from the quantum loom.

| | | | | |
|:-:|:-:|:-:|:-:|:-:|
| <img src="avatars/fractal-mandala.svg" width="120" alt="Fractal mandala"> | <img src="avatars/clockwork-orrery.svg" width="120" alt="Clockwork orrery"> | <img src="avatars/neural-galaxy.svg" width="120" alt="Neural galaxy"> | <img src="avatars/light-cathedral.svg" width="120" alt="Light cathedral"> | <img src="avatars/endless-spiral.svg" width="120" alt="Endless spiral"> |
| [fractal-mandala.svg](avatars/fractal-mandala.svg) | [clockwork-orrery.svg](avatars/clockwork-orrery.svg) | [neural-galaxy.svg](avatars/neural-galaxy.svg) | [light-cathedral.svg](avatars/light-cathedral.svg) | [endless-spiral.svg](avatars/endless-spiral.svg) |

- **Fractal mandala:** circles packed inside the gaps between other circles, with engraved rosettes.
- **Clockwork orrery:** gears that mesh as they turn, under a glass orrery with planets and moons.
- **Neural galaxy:** a spiral galaxy with a network of neurons along its arms.
- **Light cathedral:** a dome of Penrose tiles, with stained glass and light falling on the initials.
- **Endless spiral:** a spiral made of smaller copies of itself that keeps zooming in.

### Browser load

More detail means more work for the browser on every frame. The light ones are fine as a profile picture anywhere. The heavy ones can stutter on older phones or drain a laptop battery faster, so they suit a showcase page better than a page that stays open all day.

| Avatar | File size | Load |
|:--|--:|:--|
| Quantum loom | 49 KB | Light |
| Fractal mandala | 52 KB | Light |
| Neural galaxy | 159 KB | Medium |
| Clockwork orrery | 55 KB | Medium |
| Light cathedral | 140 KB | Heavy |
| Endless spiral | 112 KB | Heavy |

I rated load by how long each file takes to draw compared with the quantum loom. The heavy two take 18 to 20 times as long.

These five use CSS animation only, so all of their motion stops for readers who turn on reduced motion.

## For small sizes

I made these four for my X profile picture, so they have to read when they are tiny. Each one is a bold shape in a few flat colors.

| | | |
|:-:|:-:|:-:|
| <img src="avatars/closing-brace.svg" width="140" alt="Closing Brace"> | <img src="avatars/closing-brace.svg" width="48" alt="Closing Brace at 48 pixels"> | <img src="avatars/closing-brace.svg" width="32" alt="Closing Brace at 32 pixels"> |
| [closing-brace.svg](avatars/closing-brace.svg) | 48 px | 32 px |
| <img src="avatars/curly-caesar.svg" width="140" alt="Curly Caesar"> | <img src="avatars/curly-caesar.svg" width="48" alt="Curly Caesar at 48 pixels"> | <img src="avatars/curly-caesar.svg" width="32" alt="Curly Caesar at 32 pixels"> |
| [curly-caesar.svg](avatars/curly-caesar.svg) | 48 px | 32 px |
| <img src="avatars/slider-a.svg" width="140" alt="Slider A"> | <img src="avatars/slider-a.svg" width="48" alt="Slider A at 48 pixels"> | <img src="avatars/slider-a.svg" width="32" alt="Slider A at 32 pixels"> |
| [slider-a.svg](avatars/slider-a.svg) | 48 px | 32 px |
| <img src="avatars/brace-bird.svg" width="140" alt="Brace bird"> | <img src="avatars/brace-bird.svg" width="48" alt="Brace bird at 48 pixels"> | <img src="avatars/brace-bird.svg" width="32" alt="Brace bird at 32 pixels"> |
| [brace-bird.svg](avatars/brace-bird.svg) | 48 px | 32 px |

- **Closing Brace:** a single curly brace, cut so that its outer edge is a Roman face in profile. One missing closing brace is enough to break a program, and I write about what breaks in production. The still picture for X is [closing-brace-x.png](previews/closing-brace-x.png).
- **Curly Caesar:** a marble head with curly hair, wearing a laurel wreath made of curly braces. It goes with the marble bust on my GitHub profile. The still picture for X is [curly-caesar-x.png](previews/curly-caesar-x.png).
- **Slider A:** the letter A with a slider for its crossbar, set most of the way up. The still picture for X is [slider-a-x.png](previews/slider-a-x.png).
- **Brace bird:** my first try, a bird with a curly brace for a beak and a square pixel of light in its eye. Its still picture is [brace-bird-x.png](previews/brace-bird-x.png).

## The black hole in motion

This is how the black hole opens when the page loads. It also reacts when you tap or drag it.

<img src="previews/black-hole-intro.gif" width="320" alt="The black hole avatar opening on page load">

## Adding a new avatar

1. Put the file in the `avatars` folder.
2. Add one entry for it to `index.html` and one to the table above.

## License

Free to reuse and remix under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit Abdulsamet Atas.
