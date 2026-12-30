# Student Marks Correlation Matrix

## Project Overview
This project analyzes the correlation between student marks in different subjects using Python. It generates random marks for 10 students in Maths, Physics, Chemistry, and Biology.

## Libraries Used
- NumPy
- Pandas
- Matplotlib
- Seaborn

## Project Description
First, random student marks are generated using NumPy. The generated data is stored in a Pandas DataFrame and saved as a CSV file named `student_marks.csv`.

Next, the CSV file is loaded using NumPy's `loadtxt()` function. The correlation matrix is calculated using `corrcoef()` to identify the relationship between different subjects.

Finally, Seaborn's heatmap is used to visualize the correlation matrix with numerical values and different colors.

## Project Workflow
1. Import the required Python libraries.
2. Generate random marks for 10 students.
3. Create a DataFrame using Pandas.
4. Save the data into a CSV file.
5. Load the CSV file using NumPy.
6. Calculate the correlation matrix.
7. Visualize the results using a Seaborn heatmap.

## Key Functions
- `np.random.randint()` – Generates random marks.
- `pd.DataFrame()` – Creates a data table.
- `df.to_csv()` – Saves data into a CSV file.
- `np.loadtxt()` – Loads numerical data from a CSV file.
- `np.corrcoef()` – Calculates the correlation matrix.
- `sns.heatmap()` – Displays the correlation matrix.

## Output
The output includes a numerical correlation matrix and a heatmap showing the correlation between Maths, Physics, Chemistry, and Biology.

## Conclusion
This project demonstrates random data generation, CSV file handling, correlation analysis, and data visualization using Python libraries.
