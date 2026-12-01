# 📊 Statistics: Theory + Practical Code

A hands-on Jupyter notebook that pairs every statistics concept with a short theory recap and runnable Python code, so you can **learn the theory and see it work, side by side**.

Built for teaching: explain the idea, run the cell, show the result.

---

## 📚 What's Inside

The notebook `Statistics_Theory_with_Code.ipynb` covers 8 modules:

| Module | Topics | Code Demos |
|---|---|---|
| **1. Introduction** | Descriptive vs inferential statistics, types of data, levels of measurement | Nominal / ordinal / ratio data in pandas |
| **2. Descriptive Statistics** | Sampling, data presentation, mean / median / mode, range, variance, SD | Random, stratified, cluster and systematic sampling; 6 chart types; outlier effect on the mean |
| **3. Probability** | Addition and multiplication rules, complement, random variables, PMF / PDF, distributions, Z-score | Bernoulli, Binomial, Poisson, Uniform, Exponential, Normal; 3σ outlier removal |
| **4. Inferential Statistics** | Sampling distribution, Standard Error, CLT, hypothesis testing, p-value, confidence intervals, Type I / II errors, confusion matrix | CLT simulation, A/B test, CI coverage simulation, error-rate simulation |
| **5. Regression & Correlation** | Covariance, correlation, simple and multiple linear regression | `linregress`, statsmodels OLS, fare and delivery-time models |
| **6. ANOVA** | One-way and two-way ANOVA, F-statistic, interaction effects | `f_oneway`, manual SSB / SSW, Tukey post-hoc, interaction plot |
| **7. Chi-Square Tests** | Goodness-of-fit, test of independence | `chisquare`, `chi2_contingency` |
| **8. Non-Parametric Tests** | Mann–Whitney U, Wilcoxon signed-rank, Kruskal–Wallis | Manual rank calculations vs SciPy |

A **cheat-sheet** at the end maps each goal (compare means, test association, etc.) to the right SciPy function.

---

## 🚀 Getting Started

### Option 1: Google Colab (no setup)
1. Open [Google Colab](https://colab.research.google.com/).
2. Go to **File → Upload notebook** and select `Statistics_Theory_with_Code.ipynb`.
3. Run the first cell, then continue top to bottom.

### Option 2: Run locally

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

# 2. (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install numpy pandas scipy matplotlib statsmodels jupyter

# 4. Launch the notebook
jupyter notebook Statistics_Theory_with_Code.ipynb
```

---

## 🧰 Requirements

- Python 3.9+
- numpy
- pandas
- scipy
- matplotlib
- statsmodels
- jupyter (to run the notebook locally)

---

## 🗂️ Repository Structure

```
.
├── Statistics_Theory_with_Code.ipynb   # Main notebook (theory + code)
└── README.md
```

---

## 🎓 How to Use It for Teaching

1. Read the theory cell for the concept (formula, definition, when to use).
2. Run the code cell right below it to demonstrate the idea.
3. Tweak values (sample size, p, λ, α) and re-run to show how results change.
4. Try the **Quick Check** questions, which are answered in the code or text cells.

Random seeds are fixed (`np.random.seed(42)`), so results are reproducible.

---

## 📝 Notes

- Examples use relatable business scenarios (Swiggy, Netflix, Amazon, Paytm, Zomato).
- Two-way ANOVA uses 5 observations per cell, because testing an interaction needs more than one observation per cell.
- In the Wilcoxon example, tied ranks 2, 3, 4, 5 average to **3.5**, so W⁻ = 21. The notebook explains this.
- The p-value is defined as the probability of data *at least as extreme* as observed, assuming H₀ is true.

---

## 🤝 Contributing

Suggestions and improvements are welcome. Open an issue or submit a pull request.

## 📄 License

Add your preferred license here (e.g. MIT).

---

⭐ If this helped you learn or teach statistics, consider starring the repo!
