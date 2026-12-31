# eCommerce Cart Abandonment & Funnel Analysis (Kaggle REES46)

An end-to-end analytics project quantifying revenue lost to cart abandonment, diagnosing whether item price drives checkout hesitation, and delivering actionable recovery recommendations for product and marketing teams.

## 📊 Project Deliverables
* **1-Page PM Decision Memo (`final pm.pdf`)** — Executive summary, top revenue-leak opportunities, regression findings, data-quality limitations, and prioritized next steps.
* **SQL Verification Script (`verification.sql`)** — 4 SQLite sanity-check queries independently verifying headline funnel rates, brand-level abandoned dollars, volume-filtered conversion rates (`HAVING COUNT(*) >= 100`), and direct-purchase audits.
* **Jupyter Notebook (`*.ipynb`)** — Full data cleaning, session/item-level funnel engineering, OLS regression analysis, and exploratory analysis in Python (`pandas`, `statsmodels`).
* **Interactive Tableau Dashboards** — *[\Here](https://public.tableau.com/app/profile/vlado.seheda/viz/ECommerce_17980664602680/brandwisebreakdown)*

---

## 🔍 Key Findings
* **Headline Revenue Leak:** Across **2.5 million** user-interaction events (52-hour window), **46.18%** of carted items were never purchased—representing **10,509 abandoned items** and **$3,856,221** in uncaptured revenue.
* **Brand-Level Opportunities:**
  * **Apple** leads total lost revenue at **$2,394,755** across **3,037 abandoned items** (**$788** lost per item).
  * By contrast, **Xiaomi** averages just **$127** lost per abandoned item (**$219,171** across **1,720 abandoned items**).
* **Price Is *Not* the Primary Driver:** An OLS regression on **22,759** carted items yields `p < 0.001` (due to large sample size) but an **`R² = 0.001`**. Raw price explains only **0.1%** of the purchase decision—**99.9%** is driven by other factors such as brand, product type, buyer intent, and checkout friction.
* **Data-Quality / Tracking Finding:** **66.82%** of all purchases followed a direct `view → purchase` path with no logged cart event (`max_is_cart = 0`), indicating either an express **"Buy Now"** checkout flow or a missing `add_to_cart` tracking tag.

---

## 🚀 Recommended Next Steps
1. **Focus recovery on high-loss segments:** Prioritize **electronics, sports, and computers** (at least **$340** lost per abandoned item) and brands like **Apple, Acer, LG, and Sony** (**>$365** lost per item on average).
2. **Time checkout reminders to peak traffic:** Trigger in-app/email reminders during peak windows at **8:00 AM** and **2:00–5:00 PM**.
3. **Test targeted offers on underperforming price tiers:** Run discount or free-shipping experiments for carted items in sub-50% conversion bins: **`$0–$150`**, **`$1,610–$1,760`**, and **`$1,760–$1,900`**.
4. **Audit direct purchases:** Partner with engineering to confirm whether the `view → purchase` bypass is an intentional express-checkout feature or an instrumentation gap.

---

## 🗂️ Dataset & Reproducibility
Raw data is excluded from this repository via `.gitignore` due to GitHub's 100 MB file limit.
* **Source:** Kaggle REES46 eCommerce Behavior Data (`2019-Nov.csv`)
* **Tools Used:** Python (`pandas`, `statsmodels`, `sqlite3`), SQL (SQLite), Tableau Public

### How to Run the SQL Verification
1. Export the cleaned `session_product` table to a local SQLite database (e.g., `rees46_check.db`).
2. Open the `.db` file in **DB Browser for SQLite** (or run via Python `sqlite3`).
3. Execute `verification.sql` to reproduce the headline funnel, abandoned-dollar, and direct-purchase metrics.
