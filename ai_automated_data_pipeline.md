# AI Automated Data Pipeline
* **[More Developers Docs](https://autobotsolutions.com/god/templates/index.1.html)**:
The **AI Automated Data Pipeline** is a robust and customizable framework designed to handle data loading, validation, and preprocessing efficiently. By automating these essential steps, the pipeline ensures that raw data is transformed into a clean and structured format ready for further processing, analysis, or machine learning workflows.

{{youtube>lA9ReeDDoVk?large}}

---
# Overview

The **DataPipeline** class:
* **Automates Data Loading**: Dynamically loads data from specified file paths.
* **Performs Data Validation**: Ensures necessary file paths, columns, and configurations are present.
* **Handles Missing Data**: Processes missing values in both feature and target columns systematically.
* **Supports Flexibility**: Easily extendable to support additional preprocessing steps.

This framework caters to:
- AI/ML engineers requiring streamlined data input pipelines.
- Automated workflows for preprocessing large datasets.
- Systems focused on ensuring data completeness and consistency.

# Features

## 1. Initialization and Configuration

The **DataPipeline** class requires a configuration dictionary that contains essential keys for data processing.

**Key Configuration Requirements**:
- **data_path**: Path to the dataset file (CSV format).
- Any additional preprocessing steps based on specific use cases can be added to the configuration.

**Example Configuration**:
```
python
config = {
    "data_path": "data/customer_data.csv"
}
pipeline = DataPipeline(config)
```
**Error Handling for Missing Configurations**:
If the configuration is missing a key (e.g., **data_path**), the pipeline logs an error:

ERROR: The **data_path** key is missing in the configuration or is empty.


## 2. Data Loading and Preprocessing

The **fetch_and_preprocess()** method automates the steps of data loading, validation, and cleaning.

**Steps Involved**:
1. **Validate data_path**: Ensures the file path is correctly specified in the configuration.
2. **File Existence Check**: Logs and raises an error if the specified file doesn't exist.
3. **Load Dataset**: Reads CSV data into a Pandas DataFrame.
4. **Validate Columns**: Ensures the **target** column exists in the dataset.
5. **Handle Missing Values**:
- **Target Column**: Replaces missing values with "unknown".
- **Features**: Replaces missing values with **0**.

**Method Signature**:
```
python
def fetch_and_preprocess(self) -> Tuple[pd.DataFrame, pd.Series]:
    """
    Fetch and preprocess the data pipeline's dataset.

    - Checks configurations and data path validity.
    - Loads and validates the dataset.
    - Handles missing values in features and target column.

    :return: Processed feature DataFrame and target Series
    """
```


# Examples

## 1. Basic Data Loading and Validation

**Dataset Example**: (customer_data.csv)
| age | income  | region   | target     |
|-----|---------|----------|------------|
| 25  | 50000   | East     | Yes        |
| 30  | NaN     | West     | No         |
| NaN | 40000   | North    | NaN        |

**Pipeline Code**:
```
python
config = {"data_path": "data/customer_data.csv"}
pipeline = DataPipeline(config)
```
**Fetch and preprocess the data**
```
features, target = pipeline.fetch_and_preprocess()
print(features)
print(target)
```
**Output (Features)**:
```
age income region `
0 25.0 50000 East 1 30.0 0 West 2 0.0 40000 North
```
**Output (Target)**:
```
0 Yes 1 No 2 unknown Name: target, dtype: object
```

## 2. Handling Missing or Invalid File Paths

If the specified file in the configuration does not exist, the pipeline logs and raises a **FileNotFoundError**.

**Example**:
```
python
config = {"data_path": "data/missing_file.csv"}
pipeline = DataPipeline(config)

try:
    features, target = pipeline.fetch_and_preprocess()
except FileNotFoundError as e:
    print(f"Error: {e}")
```

**Error Output**:
```
ERROR: The specified data file 'data/missing_file.csv' does not exist. Error: Data file 'data/missing_file.csv' not found at the specified path.
```

## 3. Advanced Example: Multi-Level Validation

If additional validation is needed (e.g., ensuring specific columns exist):
```
python
class CustomDataPipeline(DataPipeline):
    def ensure_columns(self, columns):
        """
        Ensure specific columns are present in the dataset.
        """
        missing_cols = [col for col in columns if col not in self.raw_data.columns]
        if missing_cols:
            raise ValueError(f"Missing required columns: {missing_cols}")

    def fetch_and_preprocess(self):
        features, target = super().fetch_and_preprocess()
        self.raw_data = features

        # Additional validation
        self.ensure_columns(["age", "region"])
        return features, target

config = {"data_path": "data/customer_data.csv"}
pipeline = CustomDataPipeline(config)
features, target = pipeline.fetch_and_preprocess()
```

**Error Scenario**:
```
If **age** or **region** is missing:
ValueError: Missing required columns: ['age', 'region']
```

## 4. Automating Multiple Files

If data needs to be processed from multiple files dynamically:

**Example**:
```
python
file_list = ["data1.csv", "data2.csv", "data3.csv"]
config_base = {}

for file_name in file_list:
    try:
        config_base["data_path"] = file_name
        pipeline = DataPipeline(config_base)
        features, target = pipeline.fetch_and_preprocess()
        print(f"Processed data from {file_name}")
    except Exception as e:
        print(f"Error processing {file_name}: {e}")
```
# Advanced Usage

## 1. Extending for Additional Preprocessing

You can add custom data preprocessing steps by overriding the **fetch_and_preprocess()** method. For example:

**Adding a new feature**:
```
python
class ExtendedDataPipeline(DataPipeline):
    def fetch_and_preprocess(self):
        features, target = super().fetch_and_preprocess()

        # Add a new feature based on existing ones
        features['income_per_age'] = features['income'] / features['age'].replace(0, 1)
        return features, target

config = {"data_path": "data/customer_data.csv"}
pipeline = ExtendedDataPipeline(config)

features, target = pipeline.fetch_and_preprocess()
print(features)
```

## 2. Batch Integration with ML Pipelines

**Integration**:
The processed data can directly feed into machine learning pipelines for training or evaluation.

**Example Machine Learning Integration**:
```
python
from sklearn.ensemble import RandomForestClassifier
```
**Config and pipeline setup**
```
config = {"data_path": "data/customer_data.csv"}
pipeline = DataPipeline(config)
```
**Fetch processed data**
```
features, target = pipeline.fetch_and_preprocess()
```
**Train a model using the clean data**
```
model = RandomForestClassifier()
model.fit(features, target)
```


# Applications

**1. AI/ML Dataset Preparation**:
Automates the critical preprocessing steps to ensure data integrity before training machine learning models.

**2. Real-Time Data Processing**:
The class easily integrates into real-time systems with proper modifications to handle streaming data.

**3. Data Cleaning for Business Analytics**:
Ensures missing data, invalid file paths, and column issues are handled gracefully to prevent disruptions in reporting pipelines.

# Best Practices

**Validate Configurations**:
Confirm that all required configurations (e.g., **data_path**) are accurate before initializing the pipeline.

**Handle Edge Cases**:
Account for empty datasets, missing files, or absent columns to ensure robustness.

**Unit Testing**:
Test the pipeline with a variety of datasets, including ones with missing or incomplete data, to ensure consistent behavior.

# Conclusion

The **AI Automated Data Pipeline** is a versatile and user-friendly framework that simplifies data processing and validation for AI/ML workflows. With features like robust file handling, missing data management, and extendable preprocessing, the framework serves as a cornerstone for reliable data preparation. By customizing its features, users can adapt it to a wide range of automated workflows, ensuring both efficiency and accuracy.