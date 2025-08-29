# LCLC Matching Network Synthesis using LLM-Guided Optimization

This project implements a novel approach to analog circuit design by leveraging a Large Language Model (LLM) to guide a Bayesian optimizer. The goal is to design a 4-section LCLC impedance matching network that meets specific S-parameter targets for a given load.

The methodology is based on the concepts presented in the paper **"LEDRO: LLM-Enhanced Design Space Reduction and Optimization for Analog Circuits"**.

## Background & Objectives

The objective is to find the optimal values for two inductors (L1, L2) and two capacitors (C1, C2) that match a 50 Ω source to a complex load over the 2.40-2.50 GHz frequency band.

The process involves two main stages:

1.  **Dataset Generation**: A large dataset of random LCLC configurations is generated using `scikit-rf` to understand the design space.
2.  **LLM-Guided Optimization**: An iterative feedback loop is established where:
    * A Bayesian optimizer (`gp_minimize`) searches for the best component values within a given design space.
    * The best results are fed back to an LLM (such as Llama 3 or Gemini).
    * The LLM analyzes the results, reflects on the search history, and proposes a new, refined design space for the next iteration.

## System Setup & Targets

* **Topology**: Series L1 → Shunt C1 → Series L2 → Shunt C2
* **Source Impedance**: 50 Ω
* **Load Model**: 25 Ω Resistor in series with a 1.2 pF Capacitor
* **Global Component Bounds**:
    * Inductors (L): `[0.5, 20.0]` nH
    * Capacitors (C): `[0.2, 5.0]` pF

    These are the initial values, they can be easily configured to different values.

#### Performance Targets

| Parameter | Passband (2.40-2.50 GHz) | Center Freq (2.45 GHz) |
| :-------- | :----------------------- | :--------------------- |
| **S11** | ≤ -15 dB                 | ≤ -20 dB               |
| **S21** | ≥ -1.0 dB                | ≥ -0.5 dB              |

## How to Run

1.  **Install Dependencies**: Install all the required Python packages from the `dependencies.txt` file.
    ```
    pip install -r dependencies.txt
    ```
2.  **Configure API Keys (Optional)**:
    If using a commercial LLM like OpenAI or Gemini, create a `secret_keys.py` file and add your API keys:
    ```
    # secret_keys.py
    OPENAI_API_KEY = "sk-..."
    GEMINI_API_KEY = "..."
    ```
3.  **Run the Jupyter Notebook**:
    Open and run the main Jupyter Notebook (`main.ipynb` or similar). The notebook is divided into sections for:
    * Setting up simulation parameters.
    * Generating the initial dataset.
    * Running the LLM-guided optimization loop.
    * Plotting the final results.

## File Structure

* `main.ipynb`: The main Jupyter Notebook containing the entire workflow.
* `secret_keys.py`: (Optional, **should be in `.gitignore`**) Stores API keys.
* `plot.png, plot1.png, plot2.png`: Demo optimization plots.
* `lclc_network_dataset.h5`: Generated dataset.
* `dependencies.txt`: Dependencies files.
* `.gitignore`: Specifies files and folders to be ignored by Git.
* `README.md`: This file.

## Documentation and Resources

The complete documentation for this project, including the motivational research paper and a demonstration video, can be found at the following link:

[Project Resources on Google Drive](https://drive.google.com/drive/folders/1meyqG7rgfahqaNG66M7FX_yg2_EBQZp8?usp=drive_link)
