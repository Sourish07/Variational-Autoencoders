# Variational-Autoencoders

The simple notebook containing the code from my YouTube video about VAEs. Feel free to check out the video [here](https://youtu.be/2EBd-NWayB8)!

Here, we train a VAE to generate new data points from a mock "circle" dataset, and then transfer what we learn to the MNIST dataset!


### How to run code

1. Install [uv](https://docs.astral.sh/uv/getting-started/installation/)
2. If on Nvidia cards, run `uv sync --frozen`
3. Otherwise, delete `uv.lock` and run `uv sync`
4. Hit `Run All` in `main.ipynb` after selecting the virtual env in `.venv` that was created in root directory
