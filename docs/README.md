# Sparepart documentation

Sparepart is a 5-axis CNC milling site with a public order page, an admin panel with orders, and a machine operator panel. Customers send an order request with a model upload and track it by code; the admin panel reads model details from STL and tracks price, payment and shipping; the machine panel checks G-code and shows a 3D toolpath with material removal. It is a simulator only: the machine panel is not connected to any machine and never sends motion commands, and a physical emergency stop is still required.

## Contents

- [Try it](#try-it)
- [Features](#features)
- [Platforms and technology](#platforms-and-technology)
- [Source code](#source-code)

## Try it

- Open the [live demo](https://sparepart-iota.vercel.app) in a browser.
- Watch the [promo video](../assets/demo.mp4).
- See the screenshots in the [README](../README.md).

## Features

- Order request form with a model upload, and order tracking by code
- Orders with model details read from STL, price, payment and shipping
- G-code check with a 3D toolpath and material removal
- Work offsets G54 to G59, tool table, five-axis jog and overrides
- Hero that runs the real simulator on a 5-axis sample

## Platforms and technology

| | |
|---|---|
| Version | 0.1.0 |
| Category | IoT & Hardware |
| Platforms | Web |
| Built with | TypeScript, CSS |

## Source code

This repository is the public showcase. The source code is kept in a private repository and is available on request for hiring and client reviews.

Changes are listed in the [changelog](../CHANGELOG.md).
