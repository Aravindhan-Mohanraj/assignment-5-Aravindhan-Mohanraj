# DA5401 Assignment 5: Visualizing Data Veracity Challenges in Multi-Label Classification

## Objective
This assignment focuses on visualizing data quality issues in a multi-label classification problem using dimensionality reduction techniques such as **t-SNE** and **Isomap**. The goal is to identify noisy labels, outliers, and hard-to-learn samples in the **Yeast Dataset**.

## Dataset
- **Name:** Yeast Multi-label Dataset  
- **Source:** [MULAN Repository](http://mulan.sourceforge.net/datasets-mlc.html)  
- **Features:** 103 
- **Labels:** 14 functional categories  

## Tasks

### Part A - Preprocessing
1. Load feature matrix `X` and label matrix `Y`.
2. Report the number of samples and features.
3. Simplify labels into a few categories for visualization (two most frequent labels + one multi-label + "Other").
4. Apply standard scaling to normalize features.

### Part B - t-SNE Visualization
1. Apply **t-SNE** to reduce data to 2D.  
2. Experiment with different perplexity values (e.g., 5, 30, 50) and choose the best one.  
3. Plot results using color coding for simplified labels.  
4. Identify:
   - Noisy/Ambiguous Labels (mixed colors)
   - Outliers (isolated points)
   - Hard-to-learn regions (overlapping classes)

### Part C - Isomap Visualization
1. Apply **Isomap** for 2D projection.  
2. Compare Isomap with t-SNE results.  
3. Discuss how manifold complexity affects model learning.

## Tools Used
- Python 
- NumPy, Pandas  
- Matplotlib / Seaborn  
- Scikit-learn (StandardScaler, TSNE, Isomap)

## How to Run
1. Open `DA_Assignment_5.ipynb` in Jupyter Notebook.  
2. Run all cells sequentially.  
3. Ensure the following libraries are installed:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn
   ```

## Expected Output
- 2D scatter plots using t-SNE and Isomap  
- Visual identification of noisy labels, outliers, and overlapping data points  
- Comparison between local (t-SNE) and global (Isomap) structure preservation

## References
- Mulan Repository: Yeast Dataset  

