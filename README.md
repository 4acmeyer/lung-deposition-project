# How the Stokes Number Predicts Where Inhaled Aerosols Deposit

Pages: `index.html` (background) · `theory.html` · `application.html` · `methods.html` · `references.html`

Intro fluid dynamics AI project. Particle size decides whether an inhaled medicine reaches the deep lung or gets stuck in the throat — this project predicts regional deposition using the Stokes number and a Random Forest model.

**Live site:** enable GitHub Pages (steps below) and your link will be `https://<your-username>.github.io/<repo-name>/`

## Results (from the notebook, verified)
| Model | MAE | R² |
|---|---|---|
| Predict the mean (baseline) | 0.106 | — |
| Linear regression | 0.093 | 0.221 |
| **Random Forest** | **0.017** | **0.971** |

Feature importance: particle diameter 0.51, Stokes number 0.45, flow rate 0.04.

## Run the notebook
```bash
pip install numpy pandas matplotlib scikit-learn jupyter
jupyter notebook assets/inhaled_drug_deposition_starter.ipynb
```

## Publish this site on GitHub Pages (about 5 minutes, no git needed)
1. Go to github.com → New repository → name it e.g. `lung-deposition-project` → Create.
2. In the repo: **Add file → Upload files** → upload everything in this folder (`index.html`, `README.md`, and the whole `assets` folder) → Commit.
3. Repo **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main`, folder: `/ (root)` → Save.
4. Wait ~1 minute, refresh Settings → Pages — your live URL is shown there.

## Honesty note
The dataset is synthetic, built from qualitative published deposition correlations — not patient data and not the full ICRP lung model. This is stated on the site and in the notebook.
