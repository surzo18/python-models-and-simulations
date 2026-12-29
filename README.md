# Python models and simulations

How does a simple rule turn into a recognizable pattern? This collection from my 2020 NAVY coursework explores learning, recursion and cellular automata through six visual experiments.

| [Perceptron](perceptron.py) | [L-systems](l_systems.py) | [Hopfield network](hopfield.py) |
|---|---|---|
| ![Perceptron classification](preview_perceptron.png) | ![Recursive turtle drawing](preview_l_systems.png) | ![Pattern recall](preview_hopfield.png) |
| Classify points around a line. | Rewrite a short string into drawing instructions. | Explore associative memory. |

| [Forest fire](forest_fire.py) | [Find the cheese](find_the_cheese.py) | [Fern](fern.py) |
|---|---|---|
| ![Forest grid](preview_forest_fire.png) | ![Mouse navigating a grid](preview_find_a_cheese.png) | ![Fern point cloud](preview_fern.png) |
| Track trees, fire and empty cells. | Follow an agent through a small grid. | Plot a shape built from repeated transformations. |

## Start with one experiment

From the repository root, run `python l_systems.py` in a desktop Python 3 installation with Tk. Try changing the iteration count in the final call from 5 to 3. Each rewrite replaces `F` with `F-F++F-F`, so the number of forward steps changes from 1,024 to 64.

For the numerical examples, use a virtual environment and run:

```sh
python -m pip install numpy matplotlib
python perceptron.py
```

The example trains on randomly generated points and tests a new set against the line `y = 4x - 5`. For the mouse example, also install `pygame` and start the script from the repository root so it can resolve the images in `Utils/assets`.

## Notes on the original code

- [Plotting helpers](Utils/drawUtils.py) separate the visualization from the model.
- In the forest simulation, vary `empty_to_tree_p` and keep the ignition probability fixed to see how quickly the forest recovers. The original random ignition can occasionally select an out-of-range index.
- These are historical exercises with unpinned package versions. The plots illustrate individual runs.

## Authors

* **Adrián Mindek** -  [Surzo18](https://github.com/surzo18)

## License

Free for non-commercial use only.
