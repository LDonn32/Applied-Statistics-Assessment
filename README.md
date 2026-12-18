# Applied-Statistics-Assessment
My Submission for the Applied Statistics module 2025/2026 for ATU HDip in Computer Science, Data Analytics. 

## Project Overview                                                                                                       
                                                                                                                          
                                                                                                                          
This project explores the **Iris dataset** using Python and Jupyter Notebook. It focuses on petal length and petal width across three Iris species: 

Setosa, Versicolor and Virginica.                                                              
                                                                                                                
Analysis include:                                                                                                     
                                          
- **Exploratory statistics:** means, standard deviations, histograms and fitted normal distribution curves.               
- **Correlation:** Pearson correlation between petal length and petal width, overall and for each species, with scatter   
plots and lines of best fit.                                                                                              
- **Independent-samples t-tests:** pairwise comparisons of the three species for petal length and petal width.            
- **One-way ANOVA:** comparison of mean petal measurements across all three species.                                      
                                                                                                                                                                                                                                           
## Project Files                                                                                                          
                                                                                                                          
                                                                                                                          
```text                                                                                                                   
Applied-Statistics-Assessment/                                                                                            
├── problems.ipynb       # Main analysis notebook                                                                         
├── requirements.txt     # Python dependencies   
├── AGENTS.md            # Guidelines for AI agents                                                                          
└── README.md            # Project overview and setup guide                                                               
```                                                                                                                       
                                                                                                            
                                                                                                                          
## Requirements                                                                                                           
                                                                                                                          
                                                                                                                          
- Python 3                                                                                                                
- Git (to clone the repository)                                                                                           
- Jupyter Notebook or Visual Studio Code with the Jupyter extension                                                       
- A terminal (VS Code terminal, PowerShell, or a macOS/Linux shell)                                                       
                                                                                                                          
                                                                                                                          
## Setup and Installation                                                                                                 
                                                                                                                          
                                                                                                                          
### 1. Clone the repository                                                                                               
                                                                                                                          
                                                                                                                          
On GitHub, open the repository, click **Code**, and copy its HTTPS URL. Then run the following commands **in a terminal**,
replacing the example URL with the actual repository URL:                                                                 
                                                                                                                          
                                                                                                                          
```bash                                                                                                                   
git clone https://github.com/YOUR-USERNAME/Applied-Statistics-Assessment.git                                              
cd Applied-Statistics-Assessment                                                                                          
```                                                                                                                       
                                                                                                                          
                                                                                                                          
If you have already opened the project in GitHub Codespaces, you can skip cloning and open a terminal in the existing project  folder.                                                                                                           
                                                                                                                          
                                                                                                                          
### 2. Create a virtual environment (recommended)                                                                         
                                                                                                                          
                                                                                                                          
On **Windows PowerShell**:                                                                                                
                                                                                                                          
                                                                                                                          
```powershell                                                                                                             
py -m venv .venv                                                                                                          
.\.venv\Scripts\Activate.ps1                                                                                              
```                                                                                                                       
                                                                                                                          
                                                                                                                          
On **macOS, Linux or a Codespaces terminal**:                                                                             
                                                                                                                          
                                                                                                                          
```bash                                                                                                                   
python3 -m venv .venv                                                                                                     
source .venv/bin/activate                                                                                                 
```                                                                                                                       
                                                                                                                          
                                                                                                                          
The virtual environment keeps this project's Python packages separate from other projects.                                
                                                                                                                          
                                                                                                                          
### 3. Install the packages from `requirements.txt`                                                                       
                                                                                                                          
                                                                                                                          
Run this command **in the terminal, from the project folder**:                                                            
                                                                                                                          
                                                                                                                          
```bash                                                                                                                   
python -m pip install -r requirements.txt                                                                                 
```                                                                                                                       
                                                                                                                          
                                                                                                                          
This installs the packages listed in `requirements.txt`. You do **not** run the requirements file as a Python script.     
                                                                                                                          
                                                                                                                          
### 4. Open and run the notebook                                                                                          
                                                                                                                          
                                                                                                                          
1. Open the project folder in **VS Code** or **GitHub Codespaces**.                                                       
2. Open `problems.ipynb`.                                                                                                 
3. Select the Python kernel associated with `.venv` (or the environment into which you installed the requirements).       
4. Run cells from top to bottom, or select **Run All**, so that variables and results are created in the correct order.   
                                                                                                                          
                                                                                                                          
If you are using classic Jupyter Notebook instead, launch it from the activated environment using `jupyter notebook`,     
provided Jupyter is included in your installed dependencies.                                                              
                                                                                                                          
                                                                                                                          
## Interpreting the Results                                                                                               
                                                                                                                          
                                                                                                                          
The notebook uses a significance level of **α = 0.05** for hypothesis tests. When a p-value is below 0.05, the null       
hypothesis is rejected. Statistical significance does not, by itself, establish the size or practical importance of a     
difference.                                                                                                               
                                                                                                                          
                                                                                                                          
## References and Useful Resources                                                                                        
                                                                                                                          
                                                                                                                          
These resources support the dataset, statistical methods and Python implementation. More detailed citations can also be included beside the relevant notebook sections.                                                                           
                                                                                                                          
                                                                                                                          
- **Iris dataset:** [scikit-learn Iris dataset documentation](https://scikit-learn.org/stable/datasets/toy_dataset.html)  
- **Original dataset archive:** [UCI Machine Learning Repository: Iris](https://archive.ics.uci.edu/dataset/53/iris)      
- **Pearson correlation:** [SciPy `pearsonr` documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.   
stats.pearsonr.html)                                                                                                      
- **Independent-samples t-test:** [SciPy `ttest_ind` documentation](https://docs.scipy.org/doc/scipy/reference/generated/ 
scipy.stats.ttest_ind.html)                                                                                               
- **One-way ANOVA:** [SciPy `f_oneway` documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.   
f_oneway.html)                                                                                                            
- **Histogram with a normal curve:** [GeeksforGeeks tutorial](https://www.geeksforgeeks.org/python/                       
how-to-plot-normal-distribution-over-histogram-in-python/)                                                                
                                                                                                                          
                                                                                                                          
### Setup documentation                                                                                                   
                                                                                                                          
                                                                                                                          
- [GitHub: Cloning a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/              
cloning-a-repository)                                                                                                     
- [Python Packaging User Guide: Installing with pip and virtual environments](https://packaging.python.org/en/latest/guide
installing-using-pip-and-virtual-environments/)                                                                           
                                                                                                                          
                                                                                                                          
## Notes                                                                                                                  
                                                                                                                          
                                                                                                                          
The figures and tables are designed for easy reading with larger labels, spacing and colour-blind-friendly colours to io improve accessibility.                                               
                                                                                                                                    