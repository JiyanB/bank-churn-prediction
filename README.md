# Förutsägelse av kundbortfall (churn) i en bank

Individuell inlämning i kursen *Statistisk programmering och maskininlärning* (Supervised Learning, klassificering).  
Författare: Jiyan Berg

**Syfte:** Undersöka vilka kundegenskaper som hänger ihop med att en bankkund lämnar banken, och bygga modeller som uppskattar risken för enskilda kunder.

**Dataset:** [Bank Customer Churn (Kaggle)](https://www.kaggle.com/datasets/bhuviranga/customer-churn-data), 10 000 kunder (`Bank_Customer_Churn_Prediction.csv`, ligger i repot).

**Metod:** EDA, statistiska tester (Mann–Whitney U, chi-två), preprocessing med pipeline, logistisk regression och beslutsträd jämförda mot en baslinje (Dummy), tolkning av modellerna samt en förklaring för icke-teknisk publik.

## Innehåll
| Fil | Beskrivning |
|---|---|
| `churn_analysis_Jiyan_Berg.ipynb` | Notebooken med hela analysen (börja här) |
| `Bank_Customer_Churn_Prediction.csv` | Datasetet |
| `requirements.txt` | Python-paket som behövs |

## Så kör du notebooken
```bash
git clone https://github.com/JiyanB/bank-churn-prediction.git
cd bank-churn-prediction

python -m venv .venv
# Windows:  .venv\Scripts\activate
# Mac/Linux: source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook churn_analysis_Jiyan_Berg.ipynb
```
Välj **Run → Run All Cells**. Kör cellerna uppifrån och ned (senare kapitel använder modeller som tränas i tidigare kapitel). CSV-filen måste ligga i samma mapp som notebooken. Slumpfrö (`SEED = 42`) är satt, så resultaten blir desamma vid varje körning.
