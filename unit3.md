# UNIT 3 – PROCESSING AND ANALYSIS OF DATA, TESTING OF HYPOTHESES–I & CHI-SQUARE TEST
## Exam-ready notes with formulas, step-by-step numerical methods and recall flowcharts

> **Source rule:** These notes are prepared from the three Unit-3 PDFs uploaded in this chat:
> 1. *Processing and Analysis of Data*
> 2. *Testing of Hypotheses-I*
> 3. *Chi-square Test*
>
> Language is simplified for understanding and exam reproduction. Formulas and methods are retained from the notes. Where a worked example is included, it is based on the examples in the PDFs or is a small arithmetic illustration of the same method.

---

# PART A – PROCESSING AND ANALYSIS OF DATA

# 1. Meaning of Processing and Analysis of Data

## Processing of data – Definition

**Processing of data** means converting the collected raw data into a form suitable for analysis. It includes four main operations:

1. Editing
2. Coding
3. Classification
4. Tabulation

## Analysis of data – Definition

**Analysis of data** means computing certain statistical measures and studying the patterns and relationships that exist among different groups of data.

### Difference between processing and analysis

| Processing | Analysis |
|---|---|
| Prepares raw data for analysis. | Studies the prepared data. |
| Includes editing, coding, classification and tabulation. | Includes statistical calculations and finding relationships. |
| Makes data organised and usable. | Helps answer research questions and draw conclusions. |

### Overall flowchart

```mermaid
flowchart TD
 A([Collected raw data]) --> B[PROCESSING]
 B --> C[Editing]
 C --> D[Coding]
 D --> E[Classification]
 E --> F[Tabulation]
 F --> G[ANALYSIS]
 G --> H[Descriptive analysis]
 G --> I[Inferential analysis]
 H --> J[Summarise and study data]
 I --> K[Estimate population values and test hypotheses]
 J --> L([Interpretation and conclusions])
 K --> L
```

**Easy recall:** Processing = **E-C-C-T** (Edit, Code, Classify, Tabulate).

---

# 2. Editing of Data

## Definition

**Editing** is the process of examining collected raw data, especially questionnaires and schedules, to identify errors and omissions and correct them wherever possible.

## Objectives of editing

- To make data accurate and complete.
- To check consistency with other information.
- To ensure that entries are made uniformly.
- To arrange data properly for coding and tabulation.

## Types of editing

### 1. Field editing

Field editing is the checking of reporting forms by the investigator soon after the interview.

**Steps:**
1. The investigator checks the completed questionnaire.
2. Abbreviated or unclear answers are rewritten clearly.
3. The investigator checks whether entries are understandable.
4. It should preferably be done on the same day or the next day.
5. Missing information must not be filled by guessing what the respondent might have said.

### 2. Central editing

Central editing is done after all questionnaires or schedules have been completed and returned to the office.

**Steps:**
1. All forms are collected at the office.
2. A single editor or a team checks the forms.
3. Obvious errors, such as entries in the wrong place or wrong units, are corrected.
4. Missing or doubtful answers are checked using other information or by contacting the respondent.
5. If an answer cannot be corrected reliably, it is marked as “no answer”.
6. Clearly wrong replies are removed from the final results.

### Flowchart

```mermaid
flowchart TD
 A([Completed questionnaire]) --> B{Where is editing done?}
 B --> C[Field Editing]
 B --> D[Central Editing]
 C --> E[Check immediately after interview]
 E --> F[Clarify handwriting and abbreviations]
 D --> G[Check forms at office]
 G --> H[Correct obvious errors and verify missing answers]
 F --> I[Edited data]
 H --> I
```

### Difference between field and central editing

| Field editing | Central editing |
|---|---|
| Done by the investigator in the field. | Done at the office by an editor or team. |
| Done soon after the interview. | Done after all forms are returned. |
| Mainly clarifies handwriting and abbreviated answers. | Checks errors, omissions and consistency in detail. |
| Must not guess missing responses. | May verify answers from other information or respondent. |

**Recall:** Field = **immediately after interview**; Central = **after forms reach office**.

---

# 3. Coding of Data

## Definition

**Coding** means assigning numbers or other symbols to answers so that the responses can be grouped into a limited number of categories for analysis.

### Example

| Response | Code |
|---|---:|
| Yes | 1 |
| No | 2 |
| Don't know | 3 |

## Rules / characteristics of good coding

1. **Exhaustiveness:** Every possible response must fit into some category.
2. **Mutual exclusiveness:** One response must belong to only one category.
3. **Unidimensionality:** Each category should be based on only one concept.
4. Coding should suit the research problem.
5. Coding errors should be reduced to the minimum.

## Methods of coding

1. **Pre-coding:** Codes are decided while designing the questionnaire. This is useful for computer tabulation.
2. **Coding in the margin:** Codes are written beside answers using a coloured pencil.
3. **Coding sheet:** Responses are transferred from questionnaires to a separate coding sheet.

### Flowchart

```mermaid
flowchart TD
 A([Questionnaire responses]) --> B[Read each response]
 B --> C[Assign number or symbol]
 C --> D[Place response in correct category]
 D --> E[Check exhaustiveness]
 E --> F[Check mutual exclusiveness]
 F --> G[Prepare coded data for classification]
```

**Recall:** Coding = **Answer → Number/Symbol → Category**.

---

# 4. Classification of Data

## Definition

**Classification** is the process of arranging data into groups or classes based on common characteristics.

It reduces a large amount of raw data into homogeneous groups and makes meaningful comparison easier.

## Types of classification

### A. Classification according to attributes

It is based on qualitative or descriptive characteristics that cannot be measured numerically.

**Examples:** Literacy, sex, honesty.

It is of two types:

1. **Simple classification:** Only one attribute is considered. The data are divided into two groups – those possessing the attribute and those not possessing it.
2. **Manifold classification:** Two or more attributes are considered at the same time.

If `n` attributes are considered, the number of final classes is:

\[
\boxed{2^n}
\]

**Example:** If two attributes A and B are considered, the four classes are AB, Ab, aB and ab.

### B. Classification according to class intervals

It is based on quantitative characteristics that can be measured numerically.

**Examples:** Age, income, height and weight.

A class interval has:
- Lower class limit.
- Upper class limit.
- Class magnitude (difference between class limits).
- Frequency (number of observations in that class).

## Three main problems in classification by class intervals

### Problem 1: How many classes and what class magnitude?

The notes state that usually 5 to 15 classes may be used. Equal class magnitudes are preferred where possible.

**Sturges' formula:**

\[
\boxed{i=\frac{R}{1+3.3\log N}}
\]

Where:
- `i` = size of class interval.
- `R` = Range = Largest value − Smallest value.
- `N` = Number of items.

**Method to solve:**
1. Find the largest value.
2. Find the smallest value.
3. Calculate range: \(R=L-S\).
4. Find `N`, the total number of observations.
5. Substitute in Sturges' formula.
6. Calculate `i` and choose a convenient class width.

**Small example:** Suppose the largest value is 90, the smallest is 10 and there are 20 items.

\[
R=90-10=80
\]

\[
i=\frac{80}{1+3.3\log 20}
\]

Using \(\log_{10}20\approx1.301\):

\[
i\approx\frac{80}{5.293}\approx15.1
\]

So a convenient class width of about 15 may be selected.

### Problem 2: How to choose class limits?

The notes describe two types:

**1. Exclusive type**

Example: 10–20, 20–30, 30–40.

- Lower limit is included.
- Upper limit is excluded.
- A value exactly equal to 30 goes into 30–40, not 20–30.
- Suitable for continuous data that can include fractions.

**2. Inclusive type**

Example: 11–20, 21–30, 31–40.

- Both stated limits are included.
- A value exactly equal to 20 goes into 11–20.
- Suitable for discrete data measured in whole numbers.

| Exclusive | Inclusive |
|---|---|
| 10–20, 20–30 | 11–20, 21–30 |
| Upper limit excluded. | Upper limit included. |
| Used for continuous data. | Used for discrete data. |

### Problem 3: How to determine frequency?

Frequency can be found by:

1. **Tally sheet:** Mark one stroke for each item. The fifth stroke crosses the first four, making a group of five.
2. **Mechanical aids:** Sorting machines may be used for large surveys.

### Example of tally marks

| Marks | Frequency |
|---|---:|
| `||||` | 4 |
| `||||/` | 5 |
| `||||/ ||` | 7 |

### Flowchart – Classification

```mermaid
flowchart TD
 A([Collected data]) --> B{Nature of data}
 B --> C[Qualitative]
 B --> D[Quantitative]
 C --> E[Classification by attributes]
 E --> F[Simple or manifold]
 D --> G[Classification by class intervals]
 G --> H[Decide number and size of classes]
 H --> I[Choose class limits]
 I --> J[Find frequency using tally]
 F --> K([Classified data])
 J --> K
```

**Recall:** Class intervals = **Number of classes → Class limits → Frequency**.

---

# 5. Tabulation of Data

## Definition

**Tabulation** is the process of summarising raw data and presenting it in a compact form using statistical tables arranged in rows and columns.

## Importance of tabulation

1. Saves space and reduces lengthy descriptions.
2. Makes comparison easier.
3. Helps in adding data and detecting errors or omissions.
4. Provides a basis for statistical calculations.
5. Presents a large amount of information in an organised form.

## Methods of tabulation

### A. Hand tabulation

Used mainly for small studies.

1. **Direct tally method:** Tally marks are made directly from questionnaires.
2. **Listing method:** Responses are transferred to a worksheet, with one line for each questionnaire.
3. **Card sorting method:** Data are recorded on cards with holes representing codes. Cards are sorted and counted.

### B. Mechanical or electronic tabulation

Machines or computers are used to tabulate large amounts of data quickly. It depends on cost, time, size of study and availability of facilities.

## Types of tabulation

1. **Simple tabulation:** Gives information about one characteristic; usually a one-way table.
2. **Complex tabulation:** Gives information about two or more related characteristics; may be two-way, three-way or manifold.
3. **Cross tabulation:** Cross-classifies two or more variables to study their relationship.

## Characteristics of a good table

1. Clear and suitable title.
2. Distinct table number.
3. Clear row headings and column headings.
4. Units of measurement must be shown.
5. Footnotes should be placed below the table.
6. Sources of data must be mentioned.
7. Data should be properly aligned.
8. Comparable columns should be placed side by side.
9. Unnecessary details and abbreviations should be avoided.
10. Table should be simple, accurate, logical and not overcrowded.
11. Totals should be shown clearly.
12. Categories may be arranged by time, place, alphabet or magnitude.

### Flowchart

```mermaid
flowchart TD
 A([Raw data]) --> B[Arrange in rows and columns]
 B --> C[Give title and table number]
 C --> D[Add row and column headings]
 D --> E[Enter frequencies and totals]
 E --> F[Add units, source and footnotes]
 F --> G([Clear statistical table])
```

---

# 6. Special Problems in Processing Data

## A. Don't Know (DK) responses

DK responses are answers in which respondents say that they do not know.

### How to deal with DK responses

1. Design better questions to reduce DK answers.
2. Build good rapport between interviewer and respondent.
3. Estimate the DK answers from other information in the questionnaire, if possible.
4. Keep DK as a separate category if it is a genuine response.
5. If DK responses are assumed to occur randomly, distribute them among other answers in the same ratio.
6. Alternatively, exclude DK responses without increasing the number of other responses.

## B. Use of percentages

Percentages simplify numbers by converting them to a common base of 100. They help compare different groups.

### Precautions while using percentages

1. Do not average two or more percentages unless each is weighted by its group size.
2. Avoid unnecessarily large percentages.
3. Always remember the base from which the percentage is calculated.
4. For percentage decrease, take the higher figure as the base.
5. In two-dimensional tables, calculate percentages in the direction of the causal factor.

**Formula:**

\[
\boxed{\text{Percentage}=\frac{\text{Part}}{\text{Total}}\times100}
\]

---

# 7. Analysis of Data

## Definition

Analysis means calculating statistical measures and studying the relationships and patterns among data groups.

## Types of analysis

### A. Descriptive analysis

It studies and summarises the distribution of one or more variables.

It may be:

1. **Unidimensional analysis:** Study of one variable.
2. **Bivariate analysis:** Study of two variables.
3. **Multivariate analysis:** Simultaneous study of more than two variables.

### B. Inferential analysis

It uses sample data to make generalisations about the population. It mainly includes:

1. Estimation of population parameters.
2. Testing of statistical hypotheses.

### C. Correlation analysis

It studies the joint variation of two or more variables and measures the degree of relationship between them.

### D. Causal analysis / Regression analysis

It studies how one or more variables affect changes in another variable.

### Flowchart

```mermaid
flowchart TD
 A([Analysis of data]) --> B[Descriptive analysis]
 A --> C[Inferential analysis]
 B --> D[Unidimensional]
 B --> E[Bivariate]
 B --> F[Multivariate]
 B --> G[Correlation and causal analysis]
 C --> H[Estimation]
 C --> I[Testing of hypotheses]
```

---

# 8. Measures of Central Tendency

## Meaning

Measures of central tendency are statistical averages that show the central value around which the items of a series tend to cluster.

The main averages are:
1. Arithmetic mean.
2. Median.
3. Mode.
4. Geometric mean.
5. Harmonic mean.

## A. Arithmetic Mean

**Definition:** Arithmetic mean is obtained by dividing the total of all values by the total number of items.

### Formula – Individual data

\[
\boxed{\bar X=\frac{\sum X_i}{n}}
\]

### Formula – Frequency distribution

\[
\boxed{\bar X=\frac{\sum f_iX_i}{\sum f_i}}
\]

### Weighted mean

\[
\boxed{\bar X_w=\frac{\sum w_iX_i}{\sum w_i}}
\]

### Steps to solve

1. Write all given values.
2. Add all values to get \(\sum X_i\).
3. Count the number of items `n`.
4. Divide total by `n`.

For a frequency table:
1. Find midpoint/value \(X_i\).
2. Multiply each value by frequency: \(f_iX_i\).
3. Add all \(f_iX_i\).
4. Add all frequencies.
5. Divide \(\sum f_iX_i\) by \(\sum f_i\).

### Example

Values: 4, 6, 8, 10, 12.

\[
\sum X=40,\quad n=5
\]

\[
\bar X=\frac{40}{5}=\boxed{8}
\]

**Advantages:** Simple, widely used, stable and useful for further algebraic calculations.

**Limitations:** Affected by extreme values and may not be an actual item in the series.

## B. Median

**Definition:** Median is the middle value of a series after arranging the values in ascending or descending order. It divides the series into two equal parts.

### Individual data formula

If `n` is odd:

\[
\boxed{M=\text{Value of }\left(\frac{n+1}{2}\right)^{th}\text{ item}}
\]

If `n` is even:

\[
\boxed{M=\frac{\text{Value of }(n/2)^{th}\text{ item}+\text{Value of }(n/2+1)^{th}\text{ item}}{2}}
\]

### Steps to solve

1. Arrange the values in ascending order.
2. Count the number of values.
3. If odd, find the middle item.
4. If even, take the average of the two middle items.

### Example

Values: 3, 5, 7, 9, 11.

\[
n=5,\quad \frac{n+1}{2}=\frac{6}{2}=3
\]

Third item = 7.

\[
\boxed{M=7}
\]

## C. Mode

**Definition:** Mode is the value that occurs most frequently in a series.

### Steps to solve

1. Arrange or inspect the values.
2. Count how many times each value occurs.
3. The value with the highest frequency is the mode.

**Example:** 2, 3, 3, 4, 5, 3, 6.

Value 3 occurs three times.

\[
\boxed{\text{Mode}=3}
\]

**Use:** Useful for finding the most popular size, choice or item.

## D. Geometric Mean (GM)

**Definition:** Geometric mean is the nth root of the product of `n` values.

\[
\boxed{GM=\sqrt[n]{X_1X_2\cdots X_n}}
\]

**Example from the notes:** Find GM of 4, 6 and 9.

\[
GM=\sqrt[3]{4\times6\times9}
=\sqrt[3]{216}=\boxed{6}
\]

**Use:** Average percentage change, ratios and index numbers.

## E. Harmonic Mean (HM)

**Definition:** Harmonic mean is the reciprocal of the average of the reciprocals of the values.

\[
\boxed{HM=\frac{n}{\sum(1/X_i)}}
\]

**Example from the notes:** Find HM of 4, 5 and 10.

\[
HM=\frac{3}{\frac14+\frac15+\frac1{10}}
\]

\[
=\frac{3}{\frac{5+4+2}{20}}
=\frac{3}{11/20}
=\boxed{\frac{60}{11}=5.45}
\]

**Use:** Situations involving rates and time, especially when distance is constant and time varies.

### Which average should be used?

| Average | Best understood as |
|---|---|
| Mean | Total divided by number of items |
| Median | Middle value |
| Mode | Most frequent value |
| Geometric mean | Average growth / percentage change |
| Harmonic mean | Average rate when time and rate are involved |

---

# 9. Measures of Dispersion

## Meaning

Measures of dispersion show how far the values of a series are scattered around the average.

Main measures:
1. Range.
2. Mean deviation.
3. Standard deviation.
4. Coefficient of variation.

## A. Range

**Definition:** Range is the difference between the highest and lowest values.

\[
\boxed{R=L-S}
\]

Where `L` = largest value and `S` = smallest value.

**Example:** Values are 5, 8, 10, 14, 20.

\[
R=20-5=\boxed{15}
\]

Range is simple but depends only on two extreme values.

## B. Mean Deviation

**Definition:** Mean deviation is the average of the absolute deviations of values from an average. Negative signs are ignored.

From mean:

\[
\boxed{MD_{\bar X}=\frac{\sum|X_i-\bar X|}{n}}
\]

From median:

\[
\boxed{MD_M=\frac{\sum|X_i-M|}{n}}
\]

For frequency distribution:

\[
\boxed{MD=\frac{\sum f_i|X_i-A|}{\sum f_i}}
\]

Here `A` is the mean, median or mode from which deviations are calculated.

### Steps to solve

1. Calculate the required average (mean / median / mode).
2. Subtract the average from each value.
3. Ignore negative signs (take absolute values).
4. Add all absolute deviations.
5. Divide by number of items.

## C. Standard Deviation (SD)

**Definition:** Standard deviation is the square root of the average of the squares of deviations from the arithmetic mean.

### Individual data

\[
\boxed{\sigma=\sqrt{\frac{\sum(X_i-\bar X)^2}{n}}}
\]

### Frequency distribution

\[
\boxed{\sigma=\sqrt{\frac{\sum f_i(X_i-\bar X)^2}{\sum f_i}}}
\]

### Shortcut formula

\[
\boxed{\sigma=\sqrt{\frac{\sum X_i^2}{n}-\bar X^2}}
\]

For a frequency distribution:

\[
\boxed{\sigma=\sqrt{\frac{\sum f_iX_i^2}{\sum f_i}-\bar X^2}}
\]

### Steps to solve using the direct method

1. Calculate mean \(\bar X\).
2. Find deviation \(d=X_i-\bar X\).
3. Square each deviation \(d^2\).
4. Add all squared deviations.
5. Divide by `n` (or \(\sum f_i\)).
6. Take square root.

### Small example

Values: 2, 4, 6.

\[
\bar X=\frac{2+4+6}{3}=4
\]

| X | \(X-\bar X\) | \((X-\bar X)^2\) |
|---:|---:|---:|
| 2 | -2 | 4 |
| 4 | 0 | 0 |
| 6 | 2 | 4 |
| **Total** | | **8** |

\[
\sigma=\sqrt{\frac{8}{3}}=\boxed{1.633\text{ (approx.)}}
\]

## D. Variance

Variance is the square of standard deviation.

\[
\boxed{\text{Variance}=\sigma^2}
\]

## E. Coefficient of Standard Deviation

\[
\boxed{\text{Coefficient of SD}=\frac{\sigma}{\bar X}}
\]

## F. Coefficient of Variation (CV)

\[
\boxed{CV=\frac{\sigma}{\bar X}\times100}
\]

**Use:** It compares variability between two or more series.

**Decision:** Lower CV means greater consistency (less relative variation).

### Steps to compare two series using CV

1. Calculate mean of each series.
2. Calculate SD of each series.
3. Calculate CV for each.
4. Compare the CV values.
5. The series with lower CV is more consistent.

---

# 10. Skewness and Kurtosis

## Skewness – Definition

Skewness is a measure of asymmetry. It shows whether a distribution is balanced or stretched more towards one side.

### Types

1. **Symmetrical distribution:** Mean = Median = Mode; no skewness.
2. **Positive skewness:** Tail extends to the right.

\[
\text{Mode}<\text{Median}<\text{Mean}
\]

3. **Negative skewness:** Tail extends to the left.

\[
\text{Mean}<\text{Median}<\text{Mode}
\]

### Coefficient of skewness

Using mean and mode:

\[
\boxed{j=\frac{\bar X-Z}{\sigma}}
\]

If mode is not well-defined, use mean and median:

\[
\boxed{j=\frac{3(\bar X-M)}{\sigma}}
\]

Where:
- \(\bar X\) = Mean.
- `Z` = Mode.
- `M` = Median.
- \(\sigma\) = Standard deviation.

### Steps

1. Find mean, median or mode as required.
2. Find standard deviation.
3. Substitute values in the suitable formula.
4. Positive answer = positive skewness; negative answer = negative skewness.

## Kurtosis – Definition

Kurtosis measures the peakedness or flatness of a frequency distribution curve.

Types:
- **Mesokurtic:** Normal / bell-shaped curve.
- **Leptokurtic:** More peaked than normal.
- **Platykurtic:** Flatter than normal.

### Recall diagram

```text
Skewness:
Positive:  Mode < Median < Mean  → tail to right
Symmetric: Mean = Median = Mode
Negative:  Mean < Median < Mode → tail to left

Kurtosis:
Leptokurtic  → more peaked
Mesokurtic   → normal peak
Platykurtic  → flatter
```

---

# 11. Measures of Relationship: Correlation and Regression

## Correlation – Meaning

Correlation measures the degree and direction of relationship between two or more variables.

## Regression – Meaning

Regression studies the cause-and-effect or functional relationship and is used to estimate one variable based on another variable or variables.

**Important difference:**

| Correlation | Regression |
|---|---|
| Measures degree of relationship. | Studies functional / predictive relationship. |
| Shows how variables vary together. | Estimates one variable from another. |
| Does not by itself prove cause and effect. | Used for prediction of dependent variable. |

## Methods of studying relationship

### A. Cross tabulation

Used especially for nominal data. Variables are divided into categories and cross-classified in a two-way or multi-way table.

Relationships may be:
- **Symmetrical:** Both variables vary together; neither is assumed to cause the other.
- **Reciprocal:** Variables mutually influence each other.
- **Asymmetrical:** One variable is considered responsible for changes in another.

### B. Spearman's Rank Correlation

Used when observations are given in ranks (ordinal data).

\[
\boxed{r_s=1-\frac{6\sum d_i^2}{n(n^2-1)}}
\]

Where:
- \(d_i\) = Difference between the two ranks of each pair.
- `n` = Number of pairs.

### Steps to solve

1. Write the two sets of ranks.
2. Find difference \(d\) between ranks.
3. Square each difference \(d^2\).
4. Find \(\sum d^2\).
5. Substitute `n` and \(\sum d^2\) in the formula.
6. Calculate \(r_s\).

### C. Karl Pearson's Correlation Coefficient

Used to measure the degree of linear relationship between two variables.

\[
\boxed{r=\frac{\sum(X_i-\bar X)(Y_i-\bar Y)}{n\sigma_X\sigma_Y}}
\]

Shortcut form:

\[
\boxed{
r=\frac{\sum X_iY_i-n\bar X\bar Y}
{\sqrt{\left(\sum X_i^2-n\bar X^2\right)
\left(\sum Y_i^2-n\bar Y^2\right)}}
}
\]

### Steps to solve (shortcut table)

1. Make columns for `X`, `Y`, \(X^2\), \(Y^2\), and `XY`.
2. Calculate \(\sum X,\sum Y,\sum X^2,\sum Y^2,\sum XY\).
3. Calculate \(\bar X=\sum X/n\) and \(\bar Y=\sum Y/n\).
4. Substitute in the shortcut formula.
5. Interpret the result.

**Interpretation:** `r` lies between −1 and +1.
- +1 = perfect positive correlation.
- −1 = perfect negative correlation.
- 0 = no linear correlation.

**Assumptions given in the notes:** Linear relationship, variables are related, and a large number of independent causes operate so that a normal distribution is produced.

### D. Regression

Regression is used to study functional relationship and estimate the value of one variable from another.

Simple regression equations:

**Regression of Y on X:**

\[
\boxed{Y-\bar Y=b_{yx}(X-\bar X)}
\]

**Regression of X on Y:**

\[
\boxed{X-\bar X=b_{xy}(Y-\bar Y)}
\]

Regression coefficients:

\[
\boxed{b_{yx}=r\frac{\sigma_Y}{\sigma_X}}
\qquad
\boxed{b_{xy}=r\frac{\sigma_X}{\sigma_Y}}
\]

### Steps to form regression equation of X on Y

1. Calculate \(\bar X\) and \(\bar Y\).
2. Calculate correlation `r` and standard deviations if required.
3. Find \(b_{xy}=r(\sigma_X/\sigma_Y)\).
4. Substitute in \(X-\bar X=b_{xy}(Y-\bar Y)\).
5. Rearrange if required to estimate X for a given Y.

### Other relationship measures mentioned in the notes

- Multiple correlation.
- Partial correlation.
- Multiple regression.
- Yule's coefficient of association for attributes.
- Coefficient of contingency.
- Index numbers and time-series analysis.

---

# 12. Other Types of Analysis Mentioned in the Notes

## Multivariate analysis

It means simultaneous statistical analysis of more than two variables.

Main types:
1. **Multiple regression:** Predicts one dependent variable from two or more independent variables.
2. **Multiple discriminant analysis:** Predicts the group to which an entity may belong.
3. **Multivariate analysis of variance (Multi-ANOVA):** Studies among-group and within-group variance for a set of variables.
4. **Canonical analysis:** Studies relationships between sets of dependent and independent variables.

## Time-series analysis

It studies data arranged over time and helps understand changes and make short-term and long-term forecasts.

## Index numbers

Index numbers measure and compare changes in economic or social phenomena over time.

---

# PART B – TESTING OF HYPOTHESES – I

# 13. Meaning of Hypothesis

## Definition

A **hypothesis** is a proposition or tentative explanation about a phenomenon that can be tested through scientific methods.

In simple words, it is an assumption made by a researcher which is tested using collected data.

**Example:** Students who receive counselling will show a greater increase in creativity than students who do not receive counselling.

## Characteristics of a good hypothesis

1. Clear and precise.
2. Capable of being tested.
3. States relationship between variables, where applicable.
4. Limited in scope and specific.
5. Simple and understandable.
6. Consistent with known facts.
7. Testable within a reasonable time.
8. Explains the facts that created the need for investigation.

**Recall:** Clear, Testable, Related, Specific, Simple, Consistent, Timely, Explanatory.

---

# 14. Null and Alternative Hypotheses

## Null hypothesis (\(H_0\))

It is the hypothesis that assumes there is no significant difference or no relationship between the variables.

## Alternative hypothesis (\(H_a\))

It is the statement that contradicts the null hypothesis. It indicates that a difference or relationship exists.

### Example

If we want to test whether a population mean is 100:

\[
H_0:\mu=100
\]

Possible alternative hypotheses:

| Alternative hypothesis | Meaning | Test |
|---|---|---|
| \(H_a:\mu\ne100\) | Mean is different (higher or lower). | Two-tailed |
| \(H_a:\mu>100\) | Mean is greater than 100. | Right-tailed |
| \(H_a:\mu<100\) | Mean is less than 100. | Left-tailed |

**Important:** Hypotheses must be stated before drawing the sample.

---

# 15. Level of Significance (\(\alpha\))

## Definition

The **level of significance** is the maximum probability of rejecting the null hypothesis when it is actually true.

Common levels are:
- 5% = 0.05.
- 1% = 0.01.

If the level is 5%, the researcher accepts a 5% risk of rejecting a true null hypothesis.

## Decision rule

- If calculated probability is equal to or less than \(\alpha\), reject \(H_0\).
- If calculated probability is greater than \(\alpha\), do not reject \(H_0\).

When comparing test statistics with table values, use the correct one-tail or two-tail critical value.

---

# 16. Type I and Type II Errors

## Type I error

Rejecting \(H_0\) when \(H_0\) is actually true.

It is denoted by \(\alpha\).

## Type II error

Accepting \(H_0\) when \(H_0\) is actually false.

It is denoted by \(\beta\).

| Actual condition | Accept \(H_0\) | Reject \(H_0\) |
|---|---|---|
| \(H_0\) is true | Correct decision | Type I error (\(\alpha\)) |
| \(H_0\) is false | Type II error (\(\beta\)) | Correct decision |

**Recall:**
- Type I = Reject a true H0.
- Type II = Accept a false H0.

With fixed sample size, reducing Type I error may increase Type II error. Both cannot generally be reduced simultaneously without changing other conditions.

---

# 17. One-tailed and Two-tailed Tests

## Two-tailed test

Used when the alternative hypothesis says the value may be either greater or smaller.

\[
H_a:\mu\ne\mu_0
\]

At 5% significance:
- 2.5% rejection area in left tail.
- 2.5% rejection area in right tail.
- Critical values: \(Z=\pm1.96\).

## One-tailed test

Used when the alternative hypothesis predicts a particular direction.

### Left-tailed test

\[
H_a:\mu<\mu_0
\]

At 5% significance, critical value:

\[
Z=-1.645
\]

### Right-tailed test

\[
H_a:\mu>\mu_0
\]

At 5% significance, critical value:

\[
Z=+1.645
\]

### Quick selection

```mermaid
flowchart TD
 A([Read alternative hypothesis Ha]) --> B{What does Ha say?}
 B -->|Not equal to ≠| C[Two-tailed test]
 B -->|Less than <| D[Left-tailed test]
 B -->|Greater than >| E[Right-tailed test]
 C --> F[At 5%: critical values ±1.96]
 D --> G[At 5%: critical value -1.645]
 E --> H[At 5%: critical value +1.645]
```

**Remember:** `≠` means two tails; `<` means left; `>` means right.

---

# 18. Steps in Testing a Hypothesis

The standard procedure is:

1. **Make a formal statement:** Write \(H_0\) and \(H_a\).
2. **Select significance level:** Usually 5% or 1%.
3. **Select the distribution:** Decide whether Z, t, chi-square or F is suitable.
4. **Select a random sample:** Collect sample data and calculate the test statistic.
5. **Calculate probability / test value:** Find how far the sample result is from what is expected under \(H_0\).
6. **Compare and decide:** Compare calculated value with table value or compare p-value with significance level.
7. **Draw conclusion:** Reject or do not reject \(H_0\) and write the conclusion in words.

### Flowchart

```mermaid
flowchart TD
 A([Start]) --> B[State H0 and Ha]
 B --> C[Choose significance level]
 C --> D[Select suitable test / distribution]
 D --> E[Collect random sample]
 E --> F[Calculate test statistic]
 F --> G[Find table value or probability]
 G --> H{Is result in rejection region?}
 H -->|Yes| I[Reject H0]
 H -->|No| J[Do not reject H0]
 I --> K([Write conclusion])
 J --> K
```

**Exam writing tip:** Always show hypotheses, formula, substitution, calculated value, degrees of freedom if applicable, table value and final conclusion.

---

# 19. Parametric and Non-parametric Tests

## Parametric tests

These tests assume certain characteristics of the parent population, such as normality and assumptions about population parameters.

Important parametric tests in the notes:
1. Z-test.
2. t-test.
3. Chi-square test for population variance.
4. F-test.

## Non-parametric tests

These tests do not depend on assumptions about population parameters. They are often used with nominal or ordinal data.

**Note:** The chi-square test for goodness of fit and independence is treated as a non-parametric test in the Chi-square PDF.

---

# 20. How to Select the Correct Test

| Question situation | Test to use |
|---|---|
| Test one population mean; population variance known | Z-test |
| Test one mean; small sample and population variance unknown | t-test |
| Compare two means; large samples or population variances known | Z-test |
| Compare two means; small independent samples and equal unknown variances | t-test |
| Compare two related samples / before and after | Paired t-test |
| Test one sample proportion | Z-test |
| Compare two sample proportions | Z-test |
| Compare sample variance with a theoretical population variance | Chi-square test |
| Compare two population variances | F-test |
| Test goodness of fit or independence of attributes | Chi-square test |

### Test-selection flowchart

```mermaid
flowchart TD
 A([Identify what the question asks]) --> B{What is being tested?}
 B -->|One mean| C{Population variance known?}
 C -->|Yes| D[Z-test]
 C -->|No; small sample| E[t-test]
 B -->|Difference between means| F{Samples related?}
 F -->|Yes| G[Paired t-test]
 F -->|No| H{Large sample or variance known?}
 H -->|Yes| I[Z-test]
 H -->|No; small and equal variances| J[t-test]
 B -->|Proportion| K[Z-test]
 B -->|One population variance| L[Chi-square test]
 B -->|Two variances| M[F-test]
 B -->|Categorical frequencies| N[Chi-square test]
```

---

# 21. Z-Test

## Meaning

The Z-test is based on the normal probability distribution. It is used to judge the significance of a sample mean, difference between means and proportions, particularly for large samples or when population variance is known.

## A. Z-test for one population mean

### Formula – Infinite population / population variance known

\[
\boxed{Z=\frac{\bar X-\mu_0}{\sigma/\sqrt n}}
\]

Where:
- \(\bar X\) = Sample mean.
- \(\mu_0\) = Hypothesised population mean.
- \(\sigma\) = Population standard deviation.
- `n` = Sample size.

If population standard deviation is unknown but sample is large, the notes allow the sample SD as an estimate.

### Formula – Finite population

Use the finite population correction:

\[
\boxed{
Z=\frac{\bar X-\mu_0}
{\frac{\sigma}{\sqrt n}\sqrt{\frac{N-n}{N-1}}}
}
\]

Where `N` = Population size.

### Method to solve

1. Write \(H_0\) and \(H_a\).
2. Note the given values: \(\bar X,\mu_0,\sigma,n\).
3. Identify one-tail or two-tail test from \(H_a\).
4. Select the critical Z value from the table.
5. Substitute values in the formula.
6. Compare \(|Z_{cal}|\) with the critical value (or use the correct one-sided comparison).
7. State the conclusion.

## B. Z-test for difference between two independent means

Used when samples are large or population variances are known.

\[
\boxed{
Z=\frac{\bar X_1-\bar X_2}
{\sqrt{\frac{\sigma_1^2}{n_1}+\frac{\sigma_2^2}{n_2}}}
}
\]

If population variances are unknown but samples are large, sample variances may be used in their place.

### Method

1. Write \(H_0:\mu_1=\mu_2\).
2. Write \(H_a\) according to the question.
3. Calculate sample means.
4. Substitute sample sizes and variances.
5. Calculate Z.
6. Compare with table value and conclude.

## C. Z-test for one sample proportion

\[
\boxed{Z=\frac{p_s-p}{\sqrt{pq/n}}}
\]

Where:
- \(p_s\) = Sample proportion.
- `p` = Hypothesised population proportion.
- \(q=1-p\).
- `n` = Sample size.

### Method

1. Calculate sample proportion: \(p_s=x/n\).
2. Take population proportion `p` from the question.
3. Calculate \(q=1-p\).
4. Calculate standard error \(\sqrt{pq/n}\).
5. Calculate Z.
6. Compare with critical Z and conclude.

### Example from the notes – defective items

A sample of 400 items contains 34 defectives. A supplier claims that the proportion of defectives is below 10%. Test at 1% significance.

\[
p=0.10,\quad q=0.90,\quad p_s=\frac{34}{400}=0.085
\]

\[
Z=\frac{0.085-0.10}{\sqrt{0.10(0.90)/400}}
\]

\[
Z=\frac{-0.015}{0.015}=\boxed{-1.00}
\]

For a left-tailed test at 1%:

\[
Z_{critical}=-2.32
\]

Since −1.00 is not below −2.32, do not reject \(H_0\). The supplier's claim cannot be accepted at the 1% level on the basis of this sample.

## D. Z-test for difference between two proportions

When the two populations are treated as heterogeneous:

\[
\boxed{
Z=\frac{p_1-p_2}
{\sqrt{\frac{p_1q_1}{n_1}+\frac{p_2q_2}{n_2}}}
}
\]

Where \(q_1=1-p_1\) and \(q_2=1-p_2\).

When the two populations are assumed similar, the pooled proportion is used:

\[
\boxed{p_0=\frac{n_1p_1+n_2p_2}{n_1+n_2}}
\]

\[
q_0=1-p_0
\]

\[
\boxed{
Z=\frac{p_1-p_2}
{\sqrt{\frac{p_0q_0}{n_1}+\frac{p_0q_0}{n_2}}}
}
\]

### Example from the notes – Two drugs

Drug 1: 350 responses out of 600.

Drug 2: 260 responses out of 500.

\[
p_1=350/600=0.583,\quad q_1=0.417
\]

\[
p_2=260/500=0.520,\quad q_2=0.480
\]

\[
Z=\frac{0.583-0.520}
{\sqrt{\frac{0.583(0.417)}{600}+\frac{0.520(0.480)}{500}}}
\]

\[
\boxed{Z=2.093}
\]

At 5% two-tailed level, critical values are ±1.96.

Since \(2.093>1.96\), reject \(H_0\). The difference between the efficacy of the two drugs is significant.

## E. Sample proportion compared with population proportion – finite population

The notes give the standard error:

\[
\boxed{
SE_{diff}=\sqrt{\frac{pq}{n}\left(\frac{N-n}{N}\right)}
}
\]

\[
\boxed{Z=\frac{p_s-p}{SE_{diff}}}
\]

Where `N` is population size and `n` is sample size.

---

# 22. t-Test

## Meaning

The t-test is based on the t-distribution. It is used for testing the significance of a sample mean or difference between two means when the sample is small and population variance is unknown.

## A. One-sample t-test

\[
\boxed{t=\frac{\bar X-\mu_0}{s/\sqrt n}}
\]

Degrees of freedom:

\[
\boxed{df=n-1}
\]

Sample standard deviation:

\[
\boxed{s=\sqrt{\frac{\sum(X_i-\bar X)^2}{n-1}}}
\]

### Steps

1. State \(H_0\) and \(H_a\).
2. Calculate sample mean.
3. Calculate sample SD using denominator \(n-1\).
4. Calculate t using the formula.
5. Find degrees of freedom \(n-1\).
6. Obtain table t for the given significance level and tail.
7. Compare and conclude.

## B. t-Test for difference between two independent means

Used for small independent samples when population variances are unknown but assumed equal.

\[
\boxed{
t=\frac{\bar X_1-\bar X_2}
{s_p\sqrt{\frac1{n_1}+\frac1{n_2}}}
}
\]

Pooled variance:

\[
\boxed{
s_p^2=
\frac{(n_1-1)s_1^2+(n_2-1)s_2^2}
{n_1+n_2-2}
}
\]

Degrees of freedom:

\[
\boxed{df=n_1+n_2-2}
\]

### Steps

1. Write \(H_0:\mu_1=\mu_2\).
2. Calculate mean and variance of each sample.
3. Calculate pooled variance \(s_p^2\).
4. Calculate pooled SD \(s_p=\sqrt{s_p^2}\).
5. Substitute in t formula.
6. Calculate \(df=n_1+n_2-2\).
7. Compare with table t and conclude.

## C. Paired t-Test

### Meaning

Paired t-test compares two related samples. It is used in before-and-after studies or matched pairs.

### Formula

For each pair:

\[
D_i=X_i-Y_i
\]

Mean difference:

\[
\boxed{\bar D=\frac{\sum D_i}{n}}
\]

SD of differences:

\[
\boxed{
s_D=\sqrt{\frac{\sum D_i^2-n\bar D^2}{n-1}}
}
\]

Test statistic:

\[
\boxed{t=\frac{\bar D-0}{s_D/\sqrt n}}
\]

Degrees of freedom:

\[
\boxed{df=n-1}
\]

### Steps to solve paired t-test

1. Write before and after values.
2. Calculate difference \(D=X-Y\) for every pair.
3. Calculate \(D^2\).
4. Find \(\sum D\) and \(\sum D^2\).
5. Calculate \(\bar D=\sum D/n\).
6. Calculate \(s_D\).
7. Calculate t.
8. Find \(df=n-1\).
9. Compare with table value and write whether the change is significant.

### Example from the notes – Training and memory scores

The notes give nine students' scores before and after training. The differences are calculated as \(D=X-Y\).

The worked result in the notes is:

\[
\bar D=0.778,\qquad s_D=1.715
\]

\[
t=\frac{0.778}{1.715/\sqrt9}
=\frac{0.778}{0.572}
=\boxed{1.361}
\]

Degrees of freedom:

\[
df=9-1=8
\]

For the one-tailed 5% test in the direction stated in the notes, the rejection region is \(t<-1.860\). The calculated value does not fall in the rejection region. Therefore, \(H_0\) is not rejected and the training is not found effective in this example.

---

# 23. F-Test

## Meaning

The F-test is based on the F-distribution. It is used to compare the variances of two independent normal populations. It is also used in ANOVA and for testing multiple correlation.

## Formula

\[
\boxed{F=\frac{\text{Greater sample variance}}{\text{Smaller sample variance}}}
\]

\[
\boxed{F=\frac{s_1^2}{s_2^2}}
\quad \text{(put the larger variance in numerator)}
\]

Sample variances:

\[
s_1^2=\frac{\sum(X_{1i}-\bar X_1)^2}{n_1-1}
\]

\[
s_2^2=\frac{\sum(X_{2i}-\bar X_2)^2}{n_2-1}
\]

Degrees of freedom:
- Numerator: \(v_1=n_1-1\) for the larger variance.
- Denominator: \(v_2=n_2-1\) for the smaller variance.

## Steps to solve

1. State \(H_0:\sigma_1^2=\sigma_2^2\).
2. Calculate variance of sample 1.
3. Calculate variance of sample 2.
4. Put the greater variance in the numerator.
5. Calculate F.
6. Find \(v_1\) and \(v_2\).
7. Find the table F value at the given significance level.
8. If calculated F is greater than table F, reject \(H_0\); otherwise do not reject \(H_0\).

### Example from the notes

Given:
- \(n_1=9\), \(\sum(X_{1i}-\bar X_1)^2=184\).
- \(n_2=8\), \(\sum(X_{2i}-\bar X_2)^2=38\).

\[
s_1^2=\frac{184}{9-1}=\frac{184}{8}=23
\]

\[
s_2^2=\frac{38}{8-1}=\frac{38}{7}=5.43
\]

\[
F=\frac{23}{5.43}=\boxed{4.25}
\]

Degrees of freedom:

\[
v_1=8,\quad v_2=7
\]

At 5% level, table value given in the notes = 3.73.

Since \(4.25>3.73\), reject \(H_0\). The difference between the variances is significant.

## Assumptions of F-test

1. Populations are normal.
2. Samples are selected randomly.
3. Observations are independent.
4. There is no measurement error.

---

# 24. Tests for Correlation Coefficients

The notes also give tests for judging whether a sample correlation coefficient is significant.

## A. Simple correlation coefficient – t-test

\[
\boxed{
t=r_{yx}\sqrt{\frac{n-2}{1-r_{yx}^2}}
}
\]

Degrees of freedom:

\[
\boxed{df=n-2}
\]

If calculated t is less than the table value, there is no statistically significant relationship at the stated level.

## B. Partial correlation coefficient – t-test

\[
\boxed{
t=r_p\sqrt{\frac{n-k}{1-r_p^2}}
}
\]

Degrees of freedom:

\[
\boxed{df=n-k}
\]

Where `n` is number of paired observations and `k` is the number of variables involved.

## C. Multiple correlation coefficient – F-test

\[
\boxed{
F=\frac{R^2/k}{(1-R^2)/(n-k)}
}
\]

Degrees of freedom:
- \(v_1=k-1\) (numerator).
- \(v_2=n-k\) (denominator).

---

# 25. Limitations of Tests of Significance

1. Tests should not be used mechanically; they are aids to decision-making.
2. They do not explain the reasons for a difference.
3. Results are based on probability and are not absolutely certain.
4. Inferences from small samples may be less reliable.
5. Statistical tests should be combined with subject knowledge and good judgement.

---

# PART C – CHI-SQUARE TEST

# 26. Meaning of Chi-Square Test

## Definition

The **Chi-square test** (written as \(\chi^2\), pronounced “kai-square”) is a statistical test used to compare observed frequencies with expected frequencies.

It is a non-parametric test used mainly for:
1. Testing goodness of fit.
2. Testing independence or association between attributes.
3. Testing population variance (as explained in the notes).

## Main uses

### A. Goodness of fit

It checks whether observed data fit an assumed theoretical distribution, such as binomial, Poisson or normal distribution.

### B. Test of independence

It checks whether two attributes are independent or associated.

### C. Test of population variance

It compares sample variance with a specified theoretical population variance.

---

# 27. Formulae in Chi-Square Test

## A. Chi-square for observed and expected frequencies

\[
\boxed{\chi^2=\sum\frac{(O_i-E_i)^2}{E_i}}
\]

Where:
- \(O_i\) = Observed frequency.
- \(E_i\) = Expected frequency.

## B. Expected frequency for a contingency table

\[
\boxed{
E=\frac{\text{Row total}\times\text{Column total}}{\text{Grand total}}
}
\]

## C. Degrees of freedom

For goodness of fit:

\[
\boxed{df=n-1}
\]

For a contingency table:

\[
\boxed{df=(r-1)(c-1)}
\]

Where:
- `r` = Number of rows.
- `c` = Number of columns.

## D. Chi-square test for population variance

\[
\boxed{\chi^2=\frac{s^2}{\sigma_p^2}(n-1)}
\]

Where:
- \(s^2\) = Sample variance.
- \(\sigma_p^2\) = Hypothesised population variance.
- \(n-1\) = Degrees of freedom.

## E. Alternative formula for a 2 × 2 table

For a table with cell frequencies `a, b, c, d` and total `N`:

\[
\boxed{
\chi^2=\frac{N(ad-bc)^2}
{(a+b)(c+d)(a+c)(b+d)}
}
\]

This formula is only for a 2 × 2 contingency table.

## F. Yates' correction for a 2 × 2 table

When cell frequencies are small, the notes give Yates' correction:

\[
\boxed{
\chi^2_{corrected}
=\sum\frac{(|O-E|-0.5)^2}{E}
}
\]

Apply it only for a 2 × 2 table, as described in the notes.

---

# 28. Conditions for Applying Chi-Square Test

1. Observations must be collected randomly.
2. All items in the sample must be independent.
3. Expected frequencies should not be too small. The notes recommend regrouping adjoining classes if frequencies are below 10; some statisticians use 5.
4. Overall sample size should normally be at least 50.
5. Constraints should be linear.
6. Observed and expected frequencies must be grouped in the same way.
7. Total observed frequency and total expected frequency must be equal.

---

# 29. Steps to Solve Chi-Square – Goodness of Fit

### Method

1. Write the null hypothesis \(H_0\) according to the theoretical distribution.
2. Write the observed frequencies \(O\).
3. Calculate expected frequencies \(E\) using the given theoretical proportions.
4. Find \(O-E\).
5. Square the difference: \((O-E)^2\).
6. Divide by expected frequency: \((O-E)^2/E\).
7. Add all values to obtain calculated \(\chi^2\).
8. Calculate degrees of freedom: \(df=n-1\).
9. Find the table value at the given significance level.
10. Compare and write the conclusion.

### Flowchart

```mermaid
flowchart TD
 A([Observed frequencies]) --> B[State H0]
 B --> C[Calculate expected frequencies E]
 C --> D[Find O - E]
 D --> E[Square: (O - E)^2]
 E --> F[Divide by E]
 F --> G[Add all values to get chi-square]
 G --> H[Find degrees of freedom]
 H --> I[Find table value]
 I --> J{Calculated value ≥ table value?}
 J -->|Yes| K[Reject H0]
 J -->|No| L[Do not reject H0]
 K --> M([Write conclusion])
 L --> M
```

## Example 1 – Is a die unbiased? (from the notes)

A die is thrown 132 times.

| Number | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---:|---:|---:|---:|---:|---:|
| Observed O | 16 | 20 | 25 | 14 | 29 | 28 |

### Step 1: State hypothesis

- \(H_0\): Die is unbiased.
- \(H_a\): Die is biased.

### Step 2: Calculate expected frequency

For an unbiased die, each face has probability \(1/6\).

\[
E=\frac{132}{6}=22
\]

### Step 3: Prepare calculation table

| Face | O | E | O − E | (O − E)² | (O − E)²/E |
|---|---:|---:|---:|---:|---:|
| 1 | 16 | 22 | −6 | 36 | 1.636 |
| 2 | 20 | 22 | −2 | 4 | 0.182 |
| 3 | 25 | 22 | 3 | 9 | 0.409 |
| 4 | 14 | 22 | −8 | 64 | 2.909 |
| 5 | 29 | 22 | 7 | 49 | 2.227 |
| 6 | 28 | 22 | 6 | 36 | 1.636 |
| **Total** | **132** | **132** | | | **9.00** |

\[
\chi^2_{cal}=9
\]

### Step 4: Degrees of freedom

\[
df=6-1=5
\]

### Step 5: Compare

At 5% level and 5 d.f., table value = 11.071.

\[
9<11.071
\]

**Conclusion:** Do not reject \(H_0\). The difference may be due to sampling fluctuations. The die can be considered unbiased.

---

# 30. Steps to Solve Chi-Square – Test of Independence

### Method

1. Write \(H_0\): The two attributes are independent / not associated.
2. Write the observed contingency table.
3. Calculate row totals, column totals and grand total.
4. Calculate expected frequency for each cell:

\[
E=\frac{\text{Row total}\times\text{Column total}}{\text{Grand total}}
\]

5. Prepare a table containing O, E, O−E, (O−E)² and (O−E)²/E.
6. Add the last column to obtain calculated \(\chi^2\).
7. Calculate \(df=(r-1)(c-1)\).
8. Find the table value.
9. Compare calculated and table values.
10. Write the conclusion in the context of the question.

## Example 2 – Shops run by men and women in towns and villages (from the notes)

Observed data:

| Shop owner | Towns | Villages | Total |
|---|---:|---:|---:|
| Men | 17 | 18 | 35 |
| Women | 3 | 12 | 15 |
| **Total** | **20** | **30** | **50** |

### Step 1: Hypotheses

- \(H_0\): Ownership and location are independent; there is no association.
- \(H_a\): Ownership and location are associated.

### Step 2: Expected frequencies

Men in towns:

\[
E=\frac{35\times20}{50}=14
\]

Men in villages:

\[
E=\frac{35\times30}{50}=21
\]

Women in towns:

\[
E=\frac{15\times20}{50}=6
\]

Women in villages:

\[
E=\frac{15\times30}{50}=9
\]

Expected table:

| Shop owner | Towns | Villages |
|---|---:|---:|
| Men | 14 | 21 |
| Women | 6 | 9 |

### Step 3: Calculate chi-square

| Cell | O | E | O−E | (O−E)²/E |
|---|---:|---:|---:|---:|
| Men–Towns | 17 | 14 | 3 | 0.64 |
| Men–Villages | 18 | 21 | −3 | 0.43 |
| Women–Towns | 3 | 6 | −3 | 1.50 |
| Women–Villages | 12 | 9 | 3 | 1.00 |
| **Total** | | | | **3.57** |

\[
\chi^2_{cal}=3.57
\]

### Step 4: Degrees of freedom

\[
df=(r-1)(c-1)=(2-1)(2-1)=1
\]

### Step 5: Yates' correction

One observed cell frequency is below 5, so the notes also apply Yates' correction.

\[
\chi^2_{corrected}
=\frac{(2.5)^2}{14}+\frac{(2.5)^2}{21}
+\frac{(2.5)^2}{6}+\frac{(2.5)^2}{9}
\]

\[
\chi^2_{corrected}=2.478
\]

At 5% level and 1 d.f., table value = 3.841.

\[
2.478<3.841
\]

**Conclusion:** Do not reject \(H_0\). The data do not show a significant association between shop ownership and location at the 5% level.

---

# 31. Chi-Square Test for Population Variance

## When to use?

Use this test when the question asks whether the variance of a population is equal to a given or hypothesised value.

## Formula

\[
\boxed{\chi^2=\frac{s^2(n-1)}{\sigma_p^2}}
\]

Sample variance:

\[
\boxed{s^2=\frac{\sum(X_i-\bar X)^2}{n-1}}
\]

Degrees of freedom:

\[
\boxed{df=n-1}
\]

## Steps to solve

1. State \(H_0:\sigma_p^2=\) given variance.
2. Calculate sample mean \(\bar X\).
3. Calculate deviations \(X_i-\bar X\).
4. Square the deviations.
5. Add squared deviations.
6. Calculate sample variance \(s^2\).
7. Calculate \(\chi^2=s^2(n-1)/\sigma_p^2\).
8. Calculate \(df=n-1\).
9. Compare calculated value with table value.
10. Write conclusion.

### Example from the notes

A sample of 10 students has:

\[
n=10,\quad \sum(X_i-\bar X)^2=280
\]

Hypothesised population variance:

\[
\sigma_p^2=20
\]

Sample variance:

\[
s^2=\frac{280}{10-1}=\frac{280}{9}=31.11
\]

Calculated chi-square:

\[
\chi^2=\frac{31.11}{20}(10-1)
\]

\[
\boxed{\chi^2=13.999}
\]

Degrees of freedom:

\[
df=10-1=9
\]

At 5% level, table value = 16.92.

Since \(13.999<16.92\), do not reject \(H_0\). The population variance may be taken as 20 at the 5% level.

---

# 32. Yates' Correction

## Meaning

Yates' correction is a correction for continuity applied to a 2 × 2 contingency table, particularly when cell frequencies are small and the calculated result is close to the significance limit.

## Formula

\[
\boxed{
\chi^2_{corrected}
=\sum\frac{(|O-E|-0.5)^2}{E}
}
\]

## Steps

1. Calculate expected frequencies as usual.
2. Find absolute difference \(|O-E|\).
3. Subtract 0.5 from each absolute difference.
4. Square the corrected difference.
5. Divide by expected frequency.
6. Add all corrected values.
7. Compare with the same chi-square table value for the appropriate degrees of freedom.

**Remember:** Yates' correction is used only for a 2 × 2 table in the notes.

---

# 33. Properties and Uses of Chi-Square

1. It is based on frequencies, not on parameters such as mean and standard deviation.
2. It is used for testing hypotheses, not for estimation.
3. It has an additive property.
4. It can be used for complex contingency tables.
5. It is a useful non-parametric test and does not require rigid assumptions about population parameters.

## Additive property

If chi-square values from different investigations are added, their degrees of freedom are also added.

**Example from the notes:**

\[
2.5+3.2+4.1+3.7+4.5=18.0
\]

Total degrees of freedom:

\[
1+1+1+1+1=5
\]

At 5% level, table value for 5 d.f. = 11.070.

Since \(18.0>11.070\), reject the null hypothesis. The combined investigations indicate that the medicine is effective.

## Measures of strength of association

Chi-square indicates whether association is significant; it does not measure the strength of association.

### Phi coefficient

\[
\boxed{\phi=\sqrt{\frac{\chi^2}{N}}}
\]

### Coefficient of contingency

\[
\boxed{C=\sqrt{\frac{\chi^2}{\chi^2+N}}}
\]

Where `N` = Total frequency.

---

# 34. Precautions in Applying Chi-Square Test

1. Observations must be independent.
2. Do not ignore frequencies of non-occurrence.
3. Make sure total observed and expected frequencies are equal.
4. Determine degrees of freedom correctly.
5. Regroup very small expected frequencies where necessary.
6. Avoid calculation errors.
7. Use Yates' correction only in the appropriate 2 × 2 case.

---

# PART D – FINAL EXAM REVISION

# 35. Formula Sheet – Processing and Analysis

| Topic | Formula |
|---|---|
| Sturges' class interval | \(i=R/(1+3.3\log N)\) |
| Range | \(R=L-S\) |
| Mean | \(\bar X=\sum X_i/n\) |
| Mean with frequency | \(\bar X=\sum f_iX_i/\sum f_i\) |
| Weighted mean | \(\bar X_w=\sum w_iX_i/\sum w_i\) |
| Median position | \((n+1)/2\) th item (odd n) |
| Geometric mean | \(GM=\sqrt[n]{\prod X_i}\) |
| Harmonic mean | \(HM=n/\sum(1/X_i)\) |
| Mean deviation | \(MD=\sum|X_i-A|/n\) |
| Standard deviation | \(\sigma=\sqrt{\sum(X_i-\bar X)^2/n}\) |
| SD with frequency | \(\sigma=\sqrt{\sum f_i(X_i-\bar X)^2/\sum f_i}\) |
| Variance | \(\sigma^2\) |
| Coefficient of SD | \(\sigma/\bar X\) |
| Coefficient of variation | \(CV=(\sigma/\bar X)\times100\) |
| Skewness coefficient | \(j=(\bar X-Z)/\sigma\) |
| Alternative skewness | \(j=3(\bar X-M)/\sigma\) |
| Spearman rank correlation | \(r_s=1-6\sum d^2/[n(n^2-1)]\) |
| Pearson correlation | \(r=\sum (X-\bar X)(Y-\bar Y)/(n\sigma_X\sigma_Y)\) |
| Regression Y on X | \(Y-\bar Y=b_{yx}(X-\bar X)\) |
| Regression X on Y | \(X-\bar X=b_{xy}(Y-\bar Y)\) |
| Regression coefficients | \(b_{yx}=r\sigma_Y/\sigma_X;\ b_{xy}=r\sigma_X/\sigma_Y\) |

---

# 36. Formula Sheet – Hypothesis Testing

| Test / situation | Formula |
|---|---|
| One mean, Z-test | \(Z=(\bar X-\mu_0)/(\sigma/\sqrt n)\) |
| Finite population Z | \(Z=(\bar X-\mu_0)/[(\sigma/\sqrt n)\sqrt{(N-n)/(N-1)}]\) |
| Two means, Z-test | \(Z=(\bar X_1-\bar X_2)/\sqrt{\sigma_1^2/n_1+\sigma_2^2/n_2}\) |
| One proportion, Z | \(Z=(p_s-p)/\sqrt{pq/n}\) |
| Two proportions, Z | \(Z=(p_1-p_2)/\sqrt{p_1q_1/n_1+p_2q_2/n_2}\) |
| Pooled proportion | \(p_0=(n_1p_1+n_2p_2)/(n_1+n_2)\) |
| One mean, t-test | \(t=(\bar X-\mu_0)/(s/\sqrt n)\) |
| One-sample t d.f. | \(n-1\) |
| Two independent means, t | \(t=(\bar X_1-\bar X_2)/[s_p\sqrt{1/n_1+1/n_2}]\) |
| Pooled variance | \(s_p^2=[(n_1-1)s_1^2+(n_2-1)s_2^2]/(n_1+n_2-2)\) |
| Two-sample t d.f. | \(n_1+n_2-2\) |
| Paired t | \(t=\bar D/(s_D/\sqrt n)\) |
| Paired t d.f. | \(n-1\) |
| F-test | \(F=\text{larger variance}/\text{smaller variance}\) |
| Simple correlation t | \(t=r\sqrt{(n-2)/(1-r^2)}\) |
| Partial correlation t | \(t=r_p\sqrt{(n-k)/(1-r_p^2)}\) |
| Multiple correlation F | \(F=(R^2/k)/[(1-R^2)/(n-k)]\) |

---

# 37. Formula Sheet – Chi-Square

| Situation | Formula |
|---|---|
| Goodness of fit / independence | \(\chi^2=\sum (O-E)^2/E\) |
| Expected frequency | \(E=(\text{Row total}\times\text{Column total})/\text{Grand total}\) |
| Goodness-of-fit d.f. | \(n-1\) |
| Contingency table d.f. | \((r-1)(c-1)\) |
| Population variance | \(\chi^2=s^2(n-1)/\sigma_p^2\) |
| Yates correction | \(\sum (|O-E|-0.5)^2/E\) |
| Phi coefficient | \(\phi=\sqrt{\chi^2/N}\) |
| Coefficient of contingency | \(C=\sqrt{\chi^2/(\chi^2+N)}\) |

---

# 38. Critical Z Values to Remember

| Significance | One-tailed | Two-tailed |
|---|---:|---:|
| 5% | 1.645 | ±1.96 |
| 1% | 2.33 (approximately 2.32 in the notes) | ±2.58 |

For a left-tailed test, use the negative value. For a right-tailed test, use the positive value.

---

# 39. How to Identify a Numerical Question Quickly

```mermaid
flowchart TD
 A([Read the question]) --> B{What data is given?}
 B -->|Raw values / frequency table| C[Mean, Median, Mode, SD etc.]
 B -->|Class interval calculation| D[Sturges formula / classification]
 B -->|Two sets of ranks| E[Spearman rank correlation]
 B -->|Paired X and Y values| F[Pearson correlation or regression]
 B -->|One sample mean| G[Z or t test]
 B -->|Two independent means| H[Z or t test]
 B -->|Before and after / matched pairs| I[Paired t-test]
 B -->|One or two proportions| J[Z-test]
 B -->|Two variances| K[F-test]
 B -->|Observed and expected frequencies| L[Chi-square]
 B -->|Two-way frequency table| M[Chi-square independence]
 B -->|Sample variance vs given variance| N[Chi-square variance test]
```

## Numerical answer format to reproduce in the exam

For almost every hypothesis-testing numerical, write in this order:

1. **Given:** List the values from the question.
2. **Hypotheses:** \(H_0\) and \(H_a\).
3. **Test:** State Z / t / F / chi-square.
4. **Formula:** Write the correct formula.
5. **Substitution:** Put the values into the formula.
6. **Calculated value:** Show the answer.
7. **Degrees of freedom:** Wherever required.
8. **Table value:** Write the value from the statistical table.
9. **Decision:** Compare calculated and table values.
10. **Conclusion:** Explain the result in one sentence related to the question.

> **Final recall rule:** First identify what the question is testing. Then select the formula. Do not start calculations before deciding whether it is a mean, proportion, variance, correlation or frequency problem.
