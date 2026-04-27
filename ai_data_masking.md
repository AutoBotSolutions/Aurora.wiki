# AI Data Masking
* **[More Developers Docs](https://autobotsolutions.com/god/templates/index.1.html)**:
# Overview
The **ai_data_masking.py** module provides a robust and flexible framework for masking or encrypting sensitive data within datasets. It aims to prevent data leakage, secure sensitive columns, and ensure compliance with data protection and privacy regulations such as GDPR, HIPAA, and CCPA.

{{youtube>KHz65vp5O7c?large}}

---
This module allows users to:
* Selectively mask sensitive columns in datasets.
* Easily integrate the masking logic into data pipelines.
* Protect Personally Identifiable Information (PII) and other confidential data.

The associated **ai_data_masking.html** file provides additional functionalities such as interactive tutorials, advanced encryption strategies, and visual demonstrations.

----



# Introduction
Data security is a critical concern in modern data workflows. The **DataMasking** class provides tools to safeguard sensitive columns in structured datasets by replacing their original values with masked placeholders. Masking sensitive data is especially useful in:
* Creating sanitized datasets for public consumption (e.g., anonymized benchmarking datasets).
* Sharing datasets internally without disclosing unnecessary sensitive information.
* Complying with privacy regulations requiring encryption or obfuscation of confidential data.

----

# Purpose
The **ai_data_masking.py** module helps developers and data scientists:

* Implement column masking in pandas-style datasets with a flexible and extensible API.

* Simplify the process of anonymizing sensitive data such as **SSNs**, **credit card details**,

**emails**, or **phone numbers**.

* Prevent accidental data leaks during data transfers, modeling, or exploratory analysis.

* Meet strict privacy and data protection standards with minimal effort.

----

# Key Features
The **DataMasking** module offers the following key features:

* **Column Masking:**
1. Masks specified columns in a dataset by replacing their values with a fixed placeholder ("[MASKED]" by default).

* **Custom Placeholders:**
2. Accepts user-defined placeholders for more tailored anonymization needs.

* **Selective Masking Logic:**
3. Advanced masking rules can be implemented using condition-based masking techniques.

* **Error Handling and Reporting:**
4. Logs errors gracefully if masking fails (e.g., invalid column names).

* **Seamless Pandas DataFrame Integration:**
5. Works directly with Pandas DataFrames, the most commonly used format for structured data analysis in Python.

----

# How It Works

The **DataMasking** class provides a single core method: **mask_columns(data, columns)**.

## 1. Masking Sensitive Columns
The **mask_columns** method performs the following operations:

* Verifies that each input column exists in the provided DataFrame.

* Replaces the values in each specified column with the **placeholder string** ("[MASKED]" by default).

* Returns the masked DataFrame.

**Input Parameters:**

* **data:** A Pandas DataFrame containing the data to mask.

* **columns:** A list of columns in the DataFrame that need to be masked.


**Output:**

* Returns the modified DataFrame with the specified columns masked.

**Example Workflow:**

* Import the **DataMasking** class.

* Specify the sensitive columns (**columns**).

* Use the **mask_columns** method to replace sensitive values.

## 2. Error Handling and Logging
The module includes robust error handling:
* Logs warnings for invalid column names (columns not present in the DataFrame).
* Catches and logs exceptions if masking fails (e.g., if input data is not a valid DataFrame).

**Logging Examples:**
```
plaintext
INFO:root:Masking sensitive columns...
WARNING:root:Column 'SSN' not found in DataFrame.
ERROR:root:Failed to mask data: Invalid DataFrame input
```

----

# Dependencies

The module requires the following Python packages:

## Required Libraries
* **pandas:** For managing structured datasets.
* **logging:** For capturing warning, error, and info messages.

## Installation
To install the required dependencies, run:
```
bash
pip install pandas
```

----

# Usage

Below are examples of how to use the **DataMasking** module for masking sensitive columns.

## Basic Example
Mask specific columns using the default placeholder **"[MASKED]"**.

```
python
import pandas as pd
from ai_data_masking import DataMasking

# Create a sample dataset
data = pd.DataFrame({
    'Name': ['Alice', 'Bob', 'Charlie'],
    'Email': ['alice@example.com', 'bob@example.com', 'charlie@example.com'],
    'SSN': ['123-45-6789', '987-65-4321', '567-89-1234']
})
```
# **Mask sensitive columns**
```
masked_data = DataMasking.mask_columns(data, columns=['Email', 'SSN'])

print(masked_data)
```

**Output:**

```
plaintext
      Name            Email          SSN
0    Alice         [MASKED]     [MASKED]
1      Bob         [MASKED]     [MASKED]
2  Charlie         [MASKED]     [MASKED]
```

----

## Advanced Examples

### 1. Using Custom Placeholders
Replace sensitive values with a custom placeholder string instead of **[MASKED]**.

```
python
# Custom placeholder
def mask_columns_with_custom_placeholder(data, columns, placeholder="***REDACTED***"):
    for col in columns:
        if col in data.columns:
            data[col] = placeholder
    return data

masked_data = mask_columns_with_custom_placeholder(data, columns=["SSN"], placeholder="***REDACTED***")

print(masked_data)
```

**Output:**
```
plaintext
      Name            Email         SSN
0    Alice  alice@example.com  ***REDACTED***
1      Bob    bob@example.com  ***REDACTED***
2  Charlie  charlie@example.com  ***REDACTED***
```

---

### 2. Selective Masking with Conditions
Mask data based on a condition (e.g., SSNs starting with specific prefixes).

```
python
# Condition-based masking
def mask_conditionally(data, column, condition):
    data.loc[condition(data[column]), column] = "CONDITIONALLY MASKED"
    return data

# Mask all SSNs starting with '123'
masked_data = mask_conditionally(data, "SSN", lambda col: col.str.startswith("123"))

print(masked_data)
```

**Output:**
```
plaintext
      Name            Email                     SSN
0    Alice  alice@example.com  CONDITIONALLY MASKED
1      Bob    bob@example.com            987-65-4321
2  Charlie  charlie@example.com            567-89-1234
```

---

### 3. Integrating Data Masking into Pipelines
Integrate **DataMasking** into a larger data transformation pipeline.

```
python
from sklearn.pipeline import Pipeline

class MaskingTransformer:
    def __init__(self, columns):
        self.columns = columns
    
    def transform(self, data):
        return DataMasking.mask_columns(data, self.columns)
```
# **Example pipeline**
```
pipeline = Pipeline([
    ('masking', MaskingTransformer(columns=['Email', 'SSN']))
])
```
# **Apply masking and other preprocessing**
```
masked_data = pipeline.named_steps['masking'].transform(data)
print(masked_data)
```

----

# Best Practices
1. **Analyze Data Before Masking:**
- Perform exploratory analysis to identify sensitive columns requiring masking.
2. **Use Custom Placeholders:**
- Replace sensitive values with descriptive placeholders for better clarity (e.g., **"[ANONYMIZED SSN]"**).
3. **Mask Early:**
- Mask sensitive columns before any export or sharing of the dataset.
4. **Test the Masking Code on Subsets:**
- Validate masking on a small dataset before applying it to production-scale data.

----

# Extensibility and Advanced Use Cases
The **DataMasking** module can be extended to handle advanced requirements:

1. **Hashing for Obfuscation:**
- Replace sensitive values with hashed tokens using libraries like **hashlib**.

**Example: Hashing Columns**
```
python
import hashlib

def hash_columns(data, columns):
    for col in columns:
        if col in data.columns:
            data[col] = data[col].apply(lambda x: hashlib.sha256(x.encode()).hexdigest())
    return data

hashed_data = hash_columns(data, columns=["Email"])
```

2. **Encrypting Sensitive Columns:**
- Use encryption for reversible masking (e.g., library **cryptography**).

3. **Handling Multilingual Text in Datasets:**
- Extend masking methods to detect sensitive information across multiple languages.

----

# Integration Opportunities

The **DataMasking** module can be used with:
* **ETL Pipelines:**
- Embed masking into Extract-Transform-Load workflows for secure preprocessing.
* **Data Sharing Systems:**
- Prepare sanitized datasets for training, testing, or public benchmarking.
* **Database Systems:**
- Apply column masking as a preprocessing filter before database exports.

----

# Future Enhancements

The following improvements are planned or could enhance this module:
1. **Dynamic Masking:**
- Apply runtime rules to decide masking based on user roles or permissions.
2. **Reversible Encryption Masking:**
- Add encryption mechanisms to allow controlled access to original values.
3. **Integration with Emerging Privacy Libraries:**
- Leverage tools like differential privacy techniques for robust anonymization.

----

# Conclusion
The **ai_data_masking.py** module provides fast, flexible, and secure masking capabilities for sensitive data. With its Pandas DataFrame integration, logging, and extensibility, this module is a powerful tool for ensuring data privacy in modern AI and data science workflows. Use it to safeguard sensitive columns and create secure datasets that meet the highest privacy standards.