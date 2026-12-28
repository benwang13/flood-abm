# FM-ABM: Flood Mitigation Agent-Based Model

An agent-based model of how households along a flood-exposed coastline decide whether to retrofit their homes. Each household updates its belief that it should retrofit from three kinds of evidence: its own flood experience, retrofitting neighbours (social learning), and trusted information. It retrofits once that belief passes its personal threshold. The model is calibrated to the NYC Flood Vulnerability Index Survey (209 households).

The app has four pages:

| Page | What it does |
|---|---|
| **Settings** | Set every model parameter, then press **Run Simulation** in the left rail. |
| **Results** | Six figures for the last run: adoption over time, model vs. survey, adoption by elevation, belief evolution, the social network and the spatial map. |
| **Sensitivity Explorer** | Vary one parameter across a range, then drag a slider to see how every outcome and map changes. See below. |
| **Documentation** | Methods, equations and references. |

## Open it online

**App link:** _add your Streamlit link here after deploying (see "Put your own copy online" below)_

No installation is needed: open the link in any browser. The app asks for a password; ask the project team for it.

## Run it on your own computer

You need Python 3.10 or newer and git.

**One-time setup**

```bash
git clone https://github.com/erfan-amini/flood-abm.git
cd flood-abm
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

**Every time you want to open it**

```bash
cd flood-abm
source .venv/bin/activate          # Windows: .venv\Scripts\activate
streamlit run streamlit_app.py
```

The app opens at <http://localhost:8501>. Stop it with **Ctrl + C** in the terminal.

If port 8501 is busy, run `streamlit run streamlit_app.py --server.port 8502` instead.

## Using the Sensitivity Explorer

1. **Set the other parameters (optional).** Every parameter you don't vary is held at its **Settings** value.
2. **Choose what to vary.** On the **Sensitivity Explorer** page, pick a parameter, a range (**From** / **To**), how many evenly spaced values to test, and the random seeds (for example `1, 2, 3`).
3. **Press Build sweep.** The model runs once for every value × seed. For example, 5 values × 3 seeds = 15 runs, which takes well under a minute. All results are stored.
4. **Drag the slider.** Nothing is re-simulated; the slider switches between the stored results. For the selected value you see:
   - cards with the average over seeds, the lowest-to-highest seed range, the survey value, and the change from the Settings value
   - response curves across the whole range, with a line marking the slider position
   - the six Results figures for any seed you choose
5. **Download the numbers.** The tables at the bottom (averages per value, and every run) can be saved as CSV files.

Tips:

- **Choose "Number of values" so the range includes the Settings value.** For example, `1 → 5` with 5 values tests 1, 2, 3, 4, 5. The default ranges already do this.
- **Use the same seeds for every sweep.** Then differences come from the parameter, not from different random floods.
- **Expect noise.** With the defaults, results can differ by about 10 percentage points between seeds, so treat smaller differences with caution.

## Put your own copy online (Streamlit Community Cloud, free)

1. Fork this repository on GitHub.
2. Go to <https://share.streamlit.io> and sign in with GitHub.
3. Click **Create app** → **Deploy a public app from GitHub**.
4. Choose your fork, the branch you want (for example `main` or `sensitivity-explorer`), and `streamlit_app.py` as the main file.
5. Optionally pick a custom address, then click **Deploy**. The first build takes a few minutes.

The app updates automatically whenever you push to that branch.
