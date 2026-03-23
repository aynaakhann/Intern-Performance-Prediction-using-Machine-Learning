# Intern Performance Prediction

This project predicts the performance of interns (Good / Average / Poor) using a small dataset created for analysis purposes.

## Dataset
Columns:
- Attendance (%)  
- Tasks Completed  
- Average Task Score  
- Feedback Score  
- Final Performance (target)

## Approach
1. Created a dataset of 60 interns
2. Used **Logistic Regression** for prediction
3. Encoded target labels (Good/Average/Poor → numbers)
4. Split dataset into training and testing sets
5. Evaluated model accuracy
6. Predicted performance for new interns

## Insights for Mentors
1. **Attendance**: Interns with attendance <50% often struggle → focus on engagement  
2. **Task Completion & Avg_Task_Score**: High scores strongly predict success  
3. **Feedback Score**: Low scores are early indicators for additional guidance  

## Visualizations
- Average Attendance vs Final Performance (Bar Chart)  
- Average Task Score vs Final Performance (Bar Chart)  
- Average Feedback Score vs Final Performance (Bar Chart)  

## How to Run
1. Clone the repository  
2. Open `intern_performance.ipynb` in Google Colab or Jupyter Notebook  
3. Upload `intern_data.csv` and run all cells
