# DUPLICATES AND DATA QUALITY

## Preprocessing Techniques
These are all the techniques applied before training models. It is the stage where we take the raw dataset and prepare it for modeling, because an uncleaned dataset with unresolved issues distorts learning and no model performs well when trained on defective data.

> **"Garbage in, garbage out":** no model, no matter how sophisticated, can compensate for dirty or poorly understood data.

---

## Closing Data Understanding: Data Quality Thermometer
Throughout **Data Understanding**, we already explored how variables behave—whether there is skewness, extreme values, or impossible values. Before imputing, encoding, or transforming anything, we run this quality check as a bridge into **Data Preparation**:

1. **Dataset Context and Metadata:**
   * Record the shape $n \times m$ (rows by columns) and what each row represents (unit of observation).
   * Include a **data dictionary** (what each variable means, its data type, unit/scale, and key notes).
   * Record the date or time period covered by the data.

2. **Step-by-Step Quality Diagnosis:**
   * **2.1 Unit consistency:** Are all values of a given variable expressed in the same units?
   * **2.2 Plausibility of relationships:** Are there expected logical relationships (for example, a satisfied customer with high purchase volume) or obvious contradictions?
   * **2.3 Valid ranges:** Do values fall within plausible bounds without impossible values (such as negative ages or out-of-range percentages)?
   * **2.4 Missing values:** What percentage of missing values does each variable have (evaluated variable by variable)?
   * **2.5 Duplicates:** What repeated or similar records exist, and what do they imply?
   * **2.6 Categorical and format consistency:** Are there equivalent categories written differently (such as `"yes"` and `"YES"`) or formatting inconsistencies?

3. **Decision Log:** Document the decisions made—even when we choose to leave something as-is—justifying the criteria before moving into data preparation.

4. **Summary of Main Issues:** Explicitly list the most critical issues found in the dataset so they remain visible in later stages.

---

## Duplicates

There are different types of duplicates among records in a dataset. The table below summarizes how to identify them and what action is typically appropriate:

| Type | Description | Typical Action |
| :--- | :--- | :--- |
| **Exact duplicate** | All variables match across two or more records | Drop one, keep the first |
| **Partial duplicate** | Key variables (logical key) match, while other variables differ | Investigate: capture error or legitimate update? |
| **Near-duplicate** | Values are very similar but not identical (e.g., `"Excellent"` vs. `"excelente"`) | Standardize before deduplicating |

### Logical Key and Retention Criteria
A **logical key** is one or more variables that act as an identifier within the problem domain. It is especially relevant for **partial duplicates**: when two records share the same logical key but differ in other fields, we must analyze the context before acting. For instance: is it a data-entry error, a legitimate status update, or a new measurement/survey at another point in time?

Because of this, the rule is not to delete blindly, but to **evaluate the context and analytical goal** to decide whether to remove, consolidate, or keep the duplicate record.

---

## Auditing and Documentation

Documenting this entire quality-review process (known as a **data audit**) serves several purposes:

* **Reproducibility:** Another analyst can replicate your decisions.
* **Auditability:** If a model fails, you can trace whether input data issues contributed.
* **Continuous improvement:** Error patterns help improve future data collection.

### Basic Documentation Template

```text
Date: [date]
Dataset: [name]
Findings:
- Exact duplicates: [n] → Action: [drop/keep/investigate]
- Out-of-range values: [variable: n] → Action: [fix/drop/flag]
- Logical inconsistencies: [description] → Action: [investigate source]
Justification: [brief explanation of the criterion]

# #Reusable function for basic data quality auditing
def auditar_calidad_basica(df, clave_logica=None, rangos_validos=None):
  """
    Function for basic data quality auditing.

    Parameters:
    - df: pandas DataFrame
    - clave_logica: list of columns forming a unique key (optional)
    - rangos_validos: dictionary {column: (min, max)} for validation (optional)

    Returns:
    - dictionary with quality findings
    """
  hallazgos = {}

  # Exact duplicates
  hallazgos["duplicados_exactos"] = int(df.duplicated().sum())

  # Duplicates by logical key
  if clave_logica:
    hallazgos["duplicados_clave_logica"] = int(
        df.duplicated(subset=clave_logica, keep=False).sum()
    )

  # Range validation
  if rangos_validos:
    hallazgos["valores_fuera_rango"] = {}
    for col, (min_v, max_v) in rangos_validos.items():
      if col in df.columns:
        fuera = ~df[col].between(min_v, max_v)
        hallazgos["valores_fuera_rango"][col] = int(fuera.sum())

  hallazgos["fecha_auditoria"] = pd.Timestamp.now().strftime("%Y-%m-%d")
  return hallazgos