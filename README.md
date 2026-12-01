# Tiny Robot Coffee Buddy Art Jam

[![competition](https://make.fun/badge/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f.svg)](https://make.fun/bounty/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f)
[![rank](https://make.fun/badge/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f/toirant/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f/rank.svg)](https://make.fun/bounty/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f)
[![reward](https://make.fun/badge/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f/toirant/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f/reward.svg)](https://make.fun/bounty/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f)

The cutest tiny robot buddy holding a cup of coffee — entry for the
[Tiny Robot Coffee Buddy Art Jam](https://make.fun/bounty/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f)
bounty on [make.fun](https://make.fun).

## The picture

A little cream robot with big glossy eyes, a happy open smile, rosy
cheeks, a mustard scarf and a glowing antenna ball, hugging a big
terracotta mug of coffee with heart latte art and steam curling up —
drawn entirely in code, no stock image, no copied art. One big character
centred in the square, the mug front and centre in its hands, in a warm
cream / caramel / terracotta palette, so it reads at a glance and holds
up as a game icon.

## How it runs

`main.py` (Python 3, standard library only) draws the picture with a
small scanline rasterizer written from scratch — circles, ellipses,
rounded rectangles, polygons and thick lines, rendered at 2x and
downsampled for smooth edges, then encoded as PNG with zlib — and writes
it to `$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output/entry.png`).
No network is used, and both grader runs write byte-identical output.

Local grade: the program runs in ~7 seconds and writes a valid
1024x1024 PNG of ~36 KB, inside the 1024x1024 and 1 MiB caps.

## License

MIT — see [LICENSE](LICENSE).
