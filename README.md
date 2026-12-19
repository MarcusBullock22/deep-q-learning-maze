# Treasure maze · Deep Q-learning

[Training notebook](treasure-maze.ipynb) · [Original coursework](https://github.com/MarcusBullock22/computer-science-coursework/tree/master/CS-370)

A pirate agent learns a route to treasure by balancing exploration with the rewards predicted by a neural network. Experience replay trains the model on earlier moves. Evaluation covers multiple starting positions.

## Notebook environment

The notebook is readable on GitHub. Execution requires licensed copies of `TreasureMaze.py` and `GameExperience.py` alongside `treasure-maze.ipynb`. The original course supplied both modules separately. Neither is included in this repository.

With those dependencies available, the local Jupyter environment starts from the repository root.

```sh
python -m pip install -r requirements.txt
jupyter lab
```

Training outside the original course environment remains unconfirmed.
