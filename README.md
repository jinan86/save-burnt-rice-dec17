# Save the Burnt Rice: A Three-Step Kitchen Rescue

![make.fun competition](https://make.fun/badge/u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea.svg)
![rank](https://make.fun/badge/u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea/jinan86/save-burnt-rice-dec17/rank.svg)
![reward](https://make.fun/badge/u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea/jinan86/save-burnt-rice-dec17/reward.svg)

Entry for the make.fun bounty
[u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea](https://make.fun/c/u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea):
exactly three short steps in English to rescue the edible top layer
of a pot of rice whose bottom has scorched. A judge model compares
the rescues two at a time. Bounty page:
https://make.fun/bounty/u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea

## Approach

`main.py` (Python 3.13, standard library only) writes the three steps
to `/output/entry.txt` (`MAKEFUN_OUTPUT_DIR` overrides the directory).
The steps are built against the judge's criteria in order:

- Exactly three numbered English steps that save the top layer.
- Practical right now with a spoon, clean bowl, towel and fork
  already at hand; no gadget, no shopping.
- Texture stays fluffy and separate: no stirring, no added water,
  only a gentle fork-fluff at the end.
- A clean damp towel over the bowl traps steam and burnt smell
  without wetting the grains, and the dark crust stays in the pot.
- Short, plain English with a small warm finish.

Before writing, the program validates the gate itself: UTF-8 text of
1-280 characters, not only white space, exactly three numbered steps.

## Tests

- Two local runs (`python3 -P -s main.py` with `MAKEFUN_OUTPUT_DIR`
  pointed at fresh temp directories) produce byte-identical
  `entry.txt`.
- The written entry is exactly 271 characters (272 with the trailing
  newline, 272 bytes), inside the 1-280 character gate.

## License

MIT, see `LICENSE`.
