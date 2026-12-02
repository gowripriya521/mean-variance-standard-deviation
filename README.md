# 📊 Mean, Variance and Standard Deviation Calculator

\<p align="center">
&#x20; \<b>Python • NumPy • Statistical Analysis • Data Analytics\</b>
\</p>

\<p align="center">
&#x20; A Python-based statistical calculator that uses NumPy to perform mathematical and statistical operations on a 3×3 matrix, including mean, variance, standard deviation, maximum, minimum, and sum.
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Python-Programming-blue?logo=python](https://img.shields.io/badge/Python-Programming-blue?logo=python)" />
&#x20; \<img src="[https://img.shields.io/badge/NumPy-Scientific%20Computing-013243?logo=numpy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243?logo=numpy)" />
&#x20; \<img src="[https://img.shields.io/badge/Statistics-Data%20Analysis-orange](https://img.shields.io/badge/Statistics-Data%20Analysis-orange)" />
&#x20; \<img src="[https://img.shields.io/badge/Project-freeCodeCamp-green](https://img.shields.io/badge/Project-freeCodeCamp-green)" />
\</p>

---

## 📌 About the Project

The **Mean, Variance and Standard Deviation Calculator** is a Python project developed as part of the freeCodeCamp Data Analysis with Python curriculum.

This project uses the NumPy library to convert a list of nine numerical values into a 3×3 matrix and calculate important statistical measures.

It performs calculations across rows, columns, and the entire matrix to understand data distribution and statistical properties.

The project helps develop practical knowledge of Python programming, NumPy arrays, matrix operations, and fundamental statistical analysis.

## 🎯 Project Objectives

- Understand NumPy arrays and matrix operations.
- Convert a list of numbers into a 3×3 matrix.
- Calculate statistical measures using NumPy.
- Perform row-wise and column-wise calculations.
- Understand flattened matrix operations.
- Implement input validation using Python.
- Practice mathematical and statistical programming.

## ✨ Key Features

The calculator performs six statistical operations:

| Statistical Measure | Description                          |
| ------------------- | ------------------------------------ |
| Mean                | Calculates the average value         |
| Variance            | Measures data spread around the mean |
| Standard Deviation  | Measures the dispersion of values    |
| Maximum             | Finds the largest value              |
| Minimum             | Finds the smallest value             |
| Sum                 | Calculates the total of values       |

Each operation is performed in three ways:

1. Row-wise calculations.
2. Column-wise calculations.
3. Calculations across the flattened matrix.

## 🏗️ Project Architecture

```mermaid
flowchart TD
    A["User Input: List of 9 Numbers"]
    --> B["Input Validation"]

    B --> C["Convert List into NumPy Array"]

    C --> D["Reshape into 3×3 Matrix"]

    D --> E["Statistical Calculations"]

    E --> F["Row-wise Operations"]

    E --> G["Column-wise Operations"]

    E --> H["Flattened Matrix Operations"]

    F --> I["Mean, Variance, Standard Deviation"]
    G --> I
    H --> I

    I --> J["Maximum, Minimum and Sum"]

    J --> K["Return Results as Dictionary"]
```

## 🧮 Statistical Operations

The project calculates the following measures:

- **Mean:** Average of numerical values.
- **Variance:** Measures how far values spread from the mean.
- **Standard Deviation:** Square root of variance.
- **Maximum:** Highest numerical value.
- **Minimum:** Lowest numerical value.
- **Sum:** Total of all numerical values.

## 🛠️ Technologies Used

| Technology | Purpose                                      |
| ---------- | -------------------------------------------- |
| Python     | Programming language                         |
| NumPy      | Numerical calculations and matrix operations |
| Unittest   | Testing and validation                       |
| Git        | Version control                              |
| GitHub     | Code hosting                                 |

## 📂 Project Structure

```text
mean-variance-standard-deviation/
│
├── main.py
│   └── Main program for testing
│
├── mean_var_std.py
│   └── Statistical calculation function
│
├── test_module.py
│   └── Unit testing
│
├── requirements.txt
│   └── Project dependencies
│
└── README.md
    └── Project documentation
```

*Note: This is the standard freeCodeCamp project structure. Verify the actual filenames in your repository before publishing.*

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/gowripriya521/mean-variance-standard-deviation.git
```

### Step 2: Navigate to the Project

```bash
cd mean-variance-standard-deviation
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

### Step 5: Install NumPy

```bash
pip install numpy
```

Or install the project dependencies:

```bash
pip install -r requirements.txt
```

### Step 6: Run the Program

```bash
python main.py
```

## 🧪 Testing

Run the unit tests using:

```bash
python -m unittest test_module.py
```

Testing helps verify the statistical calculations and input validation.

## 📚 Concepts Learned

- Python Programming
- NumPy Arrays
- Matrix Reshaping
- Statistical Calculations
- Mean and Variance
- Standard Deviation
- Row and Column Operations
- Array Flattening
- Input Validation
- Unit Testing

## 🚀 Future Learning Goals

- Explore advanced NumPy operations.
- Practice Pandas data manipulation.
- Perform Exploratory Data Analysis (EDA).
- Create statistical data visualizations.
- Work with real-world datasets.
- Build more Python-based data analytics projects.

## 👩‍💻 About the Developer

**Gowri Priya**

Aspiring Python Developer and Data Analytics enthusiast interested in Python programming, SQL, NumPy, statistical analysis, and data visualization.

This project is part of my continuous learning journey in Python programming and Data Analytics.

## 🤝 Connect With Me

- **GitHub:** [@gowripriya521](https://github.com/gowripriya521)
- **LinkedIn:** [Gaddam Gowri Priya](https://www.linkedin.com/in/gaddam-gowripriya/)

---

\<p align="center">   \<b>Learn Statistics • Practice Python • Understand Data 📊\</b> \</p>

\<p align="center">   ⭐ If you find this project useful, consider giving it a star! \</p>
