# snarkpop

A tap game themed on zkSNARKs. Colorful shielded signals flash on a 5 by 5 grid, and you catch them before they fade. Red trackers also appear; tapping one costs points.

Each signal is worth 10 points. Tapping a tracker subtracts 5 points, and the score cannot drop below zero. A round lasts 30 seconds. When time is up, the game shows your score and a pixel avatar labeled as your encrypted identity.

This is an unofficial fan game. It is not affiliated with any protocol team.

## Live site

https://blackcapeth.github.io/snarkpop/

## How to use

The site is a single static `index.html` file. Clone the repository and open that file in a browser:

```
git clone https://github.com/blackcapeth/snarkpop.git
cd snarkpop
```

Then open `index.html` in your browser, or serve the folder with any static file server.

Choose start, then tap the colorful signals and leave the red trackers alone. Play again starts a new round of 30 seconds.
