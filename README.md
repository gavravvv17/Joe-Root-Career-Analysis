# 🏏 Joe Root — International Career Analysis

An interactive **Power BI dashboard** analyzing Joe Root's international cricket career across **Test, ODI, and T20I** formats.

The project transforms innings-level cricket data into meaningful insights about Joe Root's run scoring, consistency, batting position, scoring patterns, opposition performance, and individual innings.

---

## 📊 Dashboard Preview

### Overall Career

![Overall Dashboard](Screenshot/Vs-All.png)

### India Analysis

![India Analysis](Screenshot/Vs-India.png)

---

## 🎯 Project Objective

The objective of this project is to analyze Joe Root's international career and understand:

- How his run scoring has evolved over the years
- His batting average across different batting positions
- How frequently he scores fifties and centuries
- His overall scoring distribution
- His highest individual innings
- His performance against different oppositions
- How effectively he converts 50+ scores into centuries
- His boundary-scoring pattern through fours and sixes
- His performance across Test, ODI, and T20I formats

---

## 🎛️ Interactive Dashboard

The dashboard contains interactive filters for:

### Format

- All Formats
- Test
- ODI
- T20I

### Opposition

Users can select a specific international opponent or view Joe Root's overall career.

The selected filters dynamically update the dashboard visuals.

---

## 📈 Key Visuals

The dashboard includes:

- **Matches**
- **Total Runs**
- **Batting Average**
- **Fifties**
- **Centuries**
- **Highest Score**
- **Runs by Year**
- **Batting Average by Position**
- **Score Distribution**
- **50 → 100 Conversion Rate**
- **4s vs 6s Scatter Plot**
- **Interactive Innings List**

---

## 🧮 Key Calculations

### Batting Average

Batting average is calculated using the standard cricket formula:

**Batting Average = Total Runs ÷ Number of Dismissals**

Not-out innings are excluded from the dismissal count.

DNB (Did Not Bat) and TDNB (Team Did Not Bat) entries are excluded from batting innings calculations.


### Century Conversion Rate

The dashboard measures how effectively Joe Root converts 50+ scores into centuries:

**Century Conversion Rate = Centuries ÷ (Fifties + Centuries)**

---

## 🗂️ Data Source

The data used for this project was collected from **ESPNcricinfo**.

The dataset contains innings-level information used to analyze Joe Root's international career, including:

- Date
- Opposition
- Format
- Ground
- Innings
- Runs
- Balls Faced
- Strike Rate
- Fours
- Sixes
- Batting Position
- Dismissal

### Data Cleaning

The dataset was cleaned and prepared before being used in Power BI.

The main preprocessing steps included:

- Handling DNB and TDNB entries
- Converting unavailable batting values to null
- Handling missing dismissal values
- Separating not-out innings when calculating batting average
- Creating DAX measures for career statistics
- Creating score-range categories for scoring distribution

> **Data source:** ESPNcricinfo  
> The raw CSV dataset is intentionally not included in this repository.

---

## 🛠️ Tools Used

- **Microsoft Power BI**
- **DAX**
- **Power Query**
- **CSV / Data Cleaning**
- **ESPNcricinfo** — Data Source

---

## 📁 Project Structure

```text
JOE_ROOT-CAREER/
│
├── Screenshot/
│   ├── Vs-All.png
│   └── Vs-India.png
│
├── JR-Test.png
├── Joe-Root_Career.pbix
├── README.md
└── .gitignore