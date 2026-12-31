<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="Sparepart icon"></p>
<h1 align="center">Sparepart</h1>
<p align="center">5-axis CNC milling: an order page, an admin panel and a machine operator panel.</p>

> Simulator only. The machine panel is not connected to any machine and never sends motion commands. A physical emergency stop is still required.

## Preview

![sparepart cover](assets/cover.png)

| | |
|---|---|
| ![Order page](assets/previews/preview-1.png) | ![Services and steps](assets/previews/preview-2.png) |
| ![Order request and tracking](assets/previews/preview-3.png) | ![G-code running in the simulator](assets/previews/preview-4.png) |
| ![Finished program](assets/previews/preview-5.png) | ![Orders in the admin panel](assets/previews/preview-6.png) |

Sample orders, and a simulated machine. The iron tiger in the logo was generated with Z-Image Turbo, then traced; the illustrations are drawn from solid models of the parts, in the style of [Hairline](https://github.com/lucasmarkes/hairline).

## Features

- Order request form with a model upload, and order tracking by code
- Orders with a 360 degree 3D model, its size and volume, price, payment and shipping
- G-code check with a 3D toolpath and material removal
- Work offsets G54 to G59, tool table, five-axis jog and overrides
- Hero that runs the real simulator on a 5-axis sample

## Stack

TypeScript, React, Three.js. Ready for Supabase (database, edge function, private storage).

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source

The code is in a private repository.

[Watch the demo video](assets/demo.mp4)

<p align="center"><img src="assets/source/private-repo.png" width="760" alt="Private repository on GitHub" /><br><sub>The private repository on GitHub.</sub></p>
