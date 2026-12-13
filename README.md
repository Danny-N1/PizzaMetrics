# PizzaMetrics
## What makes a pizza successful?​

Are weekends the perfect time for a pizza? Are Classic pizzas really the best? ​

One year, 49,500 pizzas. What can the data tell us?​

Using a pizza sales dataset from Kaggle, this project aims to explore if:​


### H1 – Weekend Sales: 
More pizzas are sold during weekends (Friday–Sunday) than on weekdays (Monday–Thursday).​

### H2 – Pizza Category: 
Classic pizzas sell more than other categories​


## Data Source

The dataset used in this project is the *Pizza Sales* dataset from Kaggle:

- Zhuang, S. (No Date). *Pizza Sales* Dataset. Kaggle. Retrieved November 2026
  https://www.kaggle.com/datasets/shilongzhuang/pizza-sales

The dataset contains pizza order and sales information from 2015.
Among these are pizza sizes, unit and total prices, quantities sold, pizza category, order time and date, and pizza ingredients.

The dataset is included in this repository and is located at:

```text
Data/PizzaMetrics_data.xlsx
```
## Installation

This project uses Python 3.14.6 and Jupyter Notebook.

Install the required packages, located in `requirements.txt`:

```bash
pip install -r requirements.txt
```

Open `Notebooks/PizzaMetrics.ipynb` in VS Code and select a Python kernel.

Make sure that `PizzaMetrics_data.xlsx` is located in the `Data/` folder.


    
## Usage/Examples



1. Open `Notebooks/PizzaMetrics.ipynb` in VS Code.
2. Select a Python kernel.
3. Run the notebook from the first cell to the last cell.

The notebook:

- Loads the pizza sales data from `Data/PizzaMetrics_data.xlsx`.
- Cleans and prepares the data.
- Analyses pizza sales by weekday and creates a bar chart and a boxplot.
- Interprets the results and tests the first hypothesis.
- Analyses pizza sales by pizza category and creates a sorted boxplot.
- Interprets the results and tests the second hypothesis.





## Report
The final analysis and discussion are available in the
[PDF report](Report/PizzaMetrics_report.pdf).
## Project Structure

This project's files are structured in the following way:

```text
PSY-EXAM/
├── Data/
│   └── PizzaMetrics_data.xlsx
├── Notebooks/
│   └── PizzaMetrics.ipynb
├── Report/
│   └── PizzaMetrics_report.pdf
├── LICENSE
├── README.md
└── requirements.txt
```
## Authors

- Danny Numic [@Danny-N1](https://github.com/Danny-N1)


## Contributing

This is a school project, and is open for others to use and modify. 
No contributions or pull requests expected.


## How to Cite
Danny Numic (2026). *PizzaMetrics*. GitHub: 
https://github.com/Danny-N1/PizzaMetrics
## License

### Project
The code and documentation in this project are licensed under the MIT License.
See the [LICENSE](LICENSE) file for the full license text.

Copyright (c) 2026 Danny Numic

### Dataset
The dataset was sourced from Kaggle and remains subject to the
original dataset's terms of use.

## Artificial Intelligence (AI) Declaration
I have used OpenAI's ChatGPT as a support tool during this project. I have used AI to generate and optimize code. ChatGPT was also used to explain Python code, suggest formulations, and provide feedback on structure, functions, and documentation.

Ideas, hypotheses, analysis and design choices were all made by the me. 

## References

- ColorBrewer2. *Set2 qualitative colour scheme*. 
https://colorbrewer2.org/#type=qualitative&scheme=Set2&n=3

- FigCanvas. *Okabe–Ito colour palette*.  
https://figcanvas.com/blog/okabe-ito-palette-hex-rgb-wong-prism

- Zhuang, S. (No Date). *Pizza Sales* Dataset. Kaggle. Retrieved November 2026
  https://www.kaggle.com/datasets/shilongzhuang/pizza-sales

- Wilke, C. O. (2019). *Fundamentals of Data Visualization*.  
https://clauswilke.com/dataviz/