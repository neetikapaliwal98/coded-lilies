# coded lilies 🌷

> flowers are nice. coded ones don't wilt.

🌷 **Try it live:** https://neetikapaliwal98.github.io/coded-lilies/

A tied bunch of 3D lilies drawn from hundreds of thousands of points. The buds open, the bunch sways, and it turns as you move the mouse.

![A bunch of pink lilies made of points of light](docs/preview.png)

One HTML file. Plain JavaScript and WebGL: no libraries, no images, no build step.

## Run it

Download or clone, then double-click `index.html`.

## Controls

| Control | What it does |
| --- | --- |
| Move the mouse | Look around the bunch |
| **R** | Bloom again |
| **P** | Colour: blush moon, lavender, sunset |
| **F** | Full screen |
| **Space** | Pause |
| **H** | Hide the text |

Add `?to=Name` to the address to write a name under the bouquet.

## How it works

1. Each petal is a curved spine with a cupped cross-section, filled with random points.
2. Every point has an open position and a closed one. The shader blends between them, so the buds open.
3. Fine lines and soft points along the petal edges make the glow.

## Credit

Inspired by the point-cloud lily reel by [@_thecodingdiva_](https://instagram.com/_thecodingdiva_). The code here is written from scratch.

made by [@nikkilogsoff](https://instagram.com/nikkilogsoff) · [MIT](LICENSE)
