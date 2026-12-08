# C. elegans connectome

Open viewer.html and compare bilateral AIB activity as modeled chemical release from ASH changes. Choose Full connectome to inspect all 448 cells in the OpenWorm graph, including muscle targets. The viewer replays nine saved runs across three gains and three release settings. The release setting approximates one effect of eat-4 loss. The activity values use model units.

For a fresh simulation, install NeuroWorkflow from the pinned source below, PyTorch and NumPy. Use a CUDA or Apple Metal device. Download the pinned OpenWorm edge list, then run from this directory. The viewer builder also requires NetworkX 3.5 or later.

```sh
curl -fLO https://raw.githubusercontent.com/openworm/CElegansNeuroML/1ca08b14f4e795a973ce447565e0c97b897ee4dc/herm_full_edgelist.csv
python eat4_simulation.py herm_full_edgelist.csv eat4_result.json
python build_viewer_data.py herm_full_edgelist.csv
```

[Original NeuroWorkflow example and model assumptions](https://github.com/Kays3/neuro-workflow/tree/6dd13f389111bfa04c05c4e1f3155f6c6e38b0a4/examples/c_elegans_connectome) · [NeuroWorkflow license](LICENSE) · [Cooling-response experiment](https://doi.org/10.1038/s41467-023-44638-5)
