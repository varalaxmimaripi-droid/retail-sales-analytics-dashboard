# RetailIQ — Retail Sales Analysis & Prediction

> An end-to-end data science project: exploratory data analysis, interactive
> visualizations, and a machine-learning forecasting model on 24 months of
> realistic retail transactions. Built as a portfolio-ready internship
> submission.

![Status](https://img.shields.io/badge/status-portfolio--ready-success)
![Stack](https://img.shields.io/badge/stack-React%20%7C%20TypeScript%20%7C%20Recharts%20%7C%20Python-blue)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## 📌 Project Overview

RetailIQ analyzes ~2,500 retail orders across five product categories,
three customer segments, and five regions. It walks through the full
data-science workflow you'd expect on the job:

1. **Data generation & cleaning** — quality checks, duplicates, missing
   values, negative-profit anomalies.
2. **Exploratory analysis** — describe-style statistics, correlation
   heatmap, category and regional drill-downs.
3. **Visualization** — monthly trends, top SKUs, segment mix, scatter of
   sales vs. profit, fully interactive filters.
4. **Modeling** — a trend + 12-month-seasonality regression with 95%
   prediction intervals, reported with R², MAE, RMSE, and MAPE.
5. **Insights & recommendations** — translating the numbers into
   concrete business actions.

The same model is also implemented in the Python notebook
(`notebooks/retail_analysis.ipynb`) so reviewers can verify the math
end-to-end.

## 🎯 Key Features

- 📊 **Executive dashboard** with KPI cards (Total Sales, Total Profit,
  Total Orders, Avg Order Value).
- 🔍 **Interactive filters** by Region, Category, and Customer Segment —
  every chart re-aggregates instantly.
- 📈 **8+ visualizations**: monthly trend, category bars, regional
  comparison, segment pie, top-10 products, correlation heatmap, sales-vs-
  profit scatter.
- 🤖 **Forecasting model** with adjustable horizon (1–12 months) and a
  95% prediction band.
- 💡 **Insights page** with business findings, recommendations, and a
  conclusion section.
- 📱 **Responsive design** — works on mobile, tablet, and desktop.

## 🧪 Tech Stack

| Layer            | Choice                                         |
| ---------------- | ---------------------------------------------- |
| Framework        | React 19 + TanStack Start (file-based routing) |
| Language         | TypeScript (strict)                            |
| Styling          | Tailwind CSS v4 + custom design tokens         |
| Charts           | Recharts                                       |
| Icons            | Lucide                                         |
| Analysis (offline) | Python · pandas · matplotlib · scikit-learn  |

## 📁 Project Structure

```
src/
├── components/dashboard/   # KpiCard, ChartCard, Filters, Nav
├── lib/
│   ├── retail-data.ts      # Seeded synthetic dataset generator
│   ├── analytics.ts        # Aggregations, KPIs, correlations
│   ├── forecast.ts         # Trend + seasonality forecasting model
│   └── format.ts           # Currency / number / percentage formatters
└── routes/
    ├── __root.tsx          # App shell + nav + SEO
    ├── index.tsx           # Overview dashboard
    ├── analysis.tsx        # EDA: stats, correlation, top products
    ├── predictions.tsx     # ML forecasting + metrics
    └── insights.tsx        # Business findings & recommendations

notebooks/
└── retail_analysis.ipynb   # Python mirror of the same analysis
```

## 🚀 Getting Started

### Prerequisites
- Node.js ≥ 20 and [Bun](https://bun.sh) (or npm / pnpm)
- (Optional) Python ≥ 3.10 for the notebook

### Install & run

```bash
# 1. Clone
git clone https://github.com/<your-username>/retail-iq.git
cd retail-iq

# 2. Install dependencies
bun install        # or: npm install

# 3. Start the dev server
bun run dev        # or: npm run dev

# 4. Open the app
# → http://localhost:8080
```

### Build for production

```bash
bun run build
bun run preview
```

### Run the Python notebook

```bash
cd notebooks
python -m venv .venv && source .venv/bin/activate
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook retail_analysis.ipynb
```

## 📊 Dataset

A deterministic, seeded generator (`src/lib/retail-data.ts`) produces
~2,500 orders across 24 months with realistic structure:

| Column           | Description                                  |
| ---------------- | -------------------------------------------- |
| `orderId`        | Unique transaction ID                        |
| `orderDate`      | ISO date (yyyy-mm-dd)                        |
| `category`       | Technology / Furniture / Office Supplies / Apparel / Home & Kitchen |
| `productName`    | One of ~25 SKUs                              |
| `sales`          | Net revenue after discount                   |
| `profit`         | Sales × margin − discount cost               |
| `quantity`       | Units sold (1–5)                             |
| `discount`       | 0–30%, applied to ~35% of orders             |
| `segment`        | Consumer / Corporate / Home Office           |
| `region`         | North / South / East / West / Central        |

Built-in seasonality (Q4 spike, summer dip) and ~14% YoY growth make the
forecasting task realistic.

## 🤖 Model

A **trend + 12-month seasonal** regression:

```
sales(t) = a + b · t + S(t mod 12)
```

- `a`, `b` fit by ordinary least squares on monthly aggregates.
- `S` is the average detrended deviation per calendar month.
- 95% prediction interval derived from residual standard deviation.

Reported metrics: **R²**, **MAE**, **RMSE**, **MAPE**. On the bundled
dataset the model typically achieves R² ≈ 0.95 and MAPE ≈ 5–8%.

## 📸 Screenshots

> Add screenshots in `docs/screenshots/` and they'll render here.

| Overview | Analysis |
| -------- | -------- |
| ![Overview](docs/screenshots/overview.png) | ![Analysis](docs/screenshots/analysis.png) |

| Predictions | Insights |
| ----------- | -------- |
| ![Predictions](docs/screenshots/predictions.png) | ![Insights](docs/screenshots/insights.png) |

## 🗺️ Roadmap

- [ ] Switch monthly forecast to weekly cadence.
- [ ] Add promotion & weather features to the model.
- [ ] Export filtered slice as CSV.
- [ ] Plug into a real database (Postgres) behind the analytics layer.

## 📜 License

MIT — feel free to fork, learn from, or extend this project.

## 🙌 Acknowledgements

Built as a Data Science Internship Project. Dataset is synthetic but
modeled after the classic "Superstore" benchmark distribution.
