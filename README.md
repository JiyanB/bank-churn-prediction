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
| `.gitignore` | Håller den virtuella miljön (`.venv`) utanför repot |

## Läs utan att köra
Alla utskrifter och diagram är sparade i notebooken, så du kan läsa den direkt här på GitHub: öppna `churn_analysis_Jiyan_Berg.ipynb` i listan.

## Så kör du notebooken
Kräver Python 3.11 eller senare (testad med Python 3.12).

### 1. Klona repositoryt
```bash
git clone https://github.com/JiyanB/bank-churn-prediction.git
cd bank-churn-prediction
```

### 2. Skapa en virtuell miljö

``` bash
python -m venv .venv
```
### 3. Aktivera miljön

**Windows:**

```
.venv\Scripts\activate
```

**Mac/Linux:**

``` bash
source .venv/bin/activate
```

### 4. Installera nödvändiga paket

``` bash
python -m pip install -r requirements.txt
python -m pip install ipykernel
```

### 5. Öppna notebooken i VS Code

Öppna filen `churn_analysis_Jiyan_Berg.ipynb` i VS Code.

Kontrollera att notebooken använder projektets virtuella miljö (`.venv`)
som Python-kernel:

1.  Klicka på kernel-namnet uppe till höger i notebooken.
2.  Välj **Select Another Kernel**.
3.  Välj **Python Environments**.
4.  Välj projektets `.venv`.

**Viktigt:** Notebooken måste använda samma Python-miljö som där paketen installerades. Annars kan importfel uppstå även om paketen är korrekt installerade.

### 6. Kör analysen

Välj **Run → Run All Cells**. Kör cellerna uppifrån och ned eftersom senare kapitel använder modeller som tränas i tidigare kapitel. CSV-filen måste ligga i samma mapp som notebooken. Slumpfrö (`SEED = 42`) är satt, så resultaten blir desamma vid varje körning.

Alternativt, kör nedan kod, för att öppna i webbläsaren:

``` bash
jupyter notebook churn_analysis_Jiyan_Berg.ipynb
```
