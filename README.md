# Deliverable Extra

Modelling an undamped mass-spring system (m = 2 kg, k = 200 N/m) for INF201. The exact motion is found with sympy, and a noisy position sensor signal is analysed with an FFT and cleaned with a Butterworth low-pass filter using scipy.

How to run: Create and activate a virtual environment, then install the dependencies:

    python -m venv .venv
    source .venv/bin/activate        # Windows: .venv\Scripts\activate
    pip install -r requirements.txt

Open Deliverable_extra_lisa_1.ipynb in Jupyter (jupyter lab) and run all cells from top to bottom. generate_data.py must be in the same folder as the notebook.

Running the notebook prints the exact solution, the two dominant frequencies and the RMSE before and after filtering, and saves the three-panel figure as figure.png.