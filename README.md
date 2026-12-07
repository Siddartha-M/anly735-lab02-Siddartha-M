# ANLY 735 Replication Laboratory #2 — Can the Model Keep Learning?

This proxy replication tests adaptation to a change in a synthetic classification task. It compares continued training, fresh initialization, and continued training with Adam's state reset across paired seeds 42–51.

[Replication repository](https://github.com/Siddartha-M/anly735-lab02-Siddartha-M) · [Assigned survey](https://arxiv.org/abs/2411.04832v2)

## Render the report

From the repository root, run this command with Quarto. The integration was rendered with Quarto 1.10.18.

```sh
quarto render replication-lab.qmd --to docx
```

The command creates `replication-lab.docx` from the saved figures and bibliography. Rendering requires no Python environment or training run.

## Reproduce the experiment

1. Open `ANLY735_Lab02_Plasticity_Loss.ipynb` in Google Colab and select a CPU runtime.
2. Compare the runtime with `results/session_info.txt`. The saved run used Python 3.13.18, PyTorch 2.14.1+cpu, NumPy 2.4.6, pandas 2.2.3, and Matplotlib 3.10.0. Version recovered from the original generated PNG metadata without rerunning the experiment.
3. Run the notebook from top to bottom in a fresh session. It generates the synthetic data, runs all ten seeds, and writes outputs to `lab02_results/` in Colab.
4. The last cell downloads `ANLY735_Lab02_Results.zip`. Extract it separately and compare regenerated metrics against the saved CSVs in `results/`. Record runtime or package differences when comparing runs.

## Saved outputs

- `learning_curves.csv` contains checkpoints by seed, phase, and condition.
- `per_seed_metrics.csv` contains one adaptation summary per seed and condition.
- `summary_means.csv` and `summary_std.csv` aggregate the per-seed metrics by condition.
- `paired_differences.csv` summarizes within-seed differences against Fresh.
- `session_info.txt` records the environment, configuration, and runtime through figure generation.
- Four PNGs show initial learning, new-task loss, new-task accuracy, and old-task retention.
