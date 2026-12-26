# Gosper Curve implemented in Rust

[![CI](https://github.com/Gjacquenot/GosperCurveRust/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Gjacquenot/GosperCurveRust/actions/workflows/ci.yml)

This repository contains a simple pet project in Rust that generates
Gosper curves, that are recursive space filling curves.

Run `cargo run --release` to build and run the program, and `cargo test` to run
the tests. Rust 1.85 or later is required.

Program is run without argument and creates a list of PNG images that
illustrate the recursive creation of the fractal.

It uses [plotters](https://github.com/plotters-rs/plotters) library to generate PNG images.

A Python implementation is also available
[here](https://github.com/Gjacquenot/GosperCurve).

![Alt text](./gosper_curve_5.png)