### VISUALIZATION PROJECT: HUMAN RESOURCES

This is a HR Project meant for Data Visualization and PCA for machine learning purposes. The objective is to explore and visualize any trends, relationships and other findings present in the data.

The dataset has 311 rows and 36 columns. It has information about employees personal details eg: name, marital status, date of birth, race, salary, department etc and information about their performance in the workplace. 

---

### EDA

Import necessary libraries and load the data set. Explore the data eg: the shape, datatypes, missing values, unique values, five point summary of the numerical columns. Visualize the distribution of the target variable to understand what you are working with.

Findings:

- There are missing values in date of termination which is due to the fact that some employees are actively working in the company and manager ID which is filled with the appropriate manager ID.
- The columns have the correct data types.
- The salary distribution is skewed to the left. 
- Most employees earn between 45000-100000.
- The highest paid employee earns 250000 and is in the executive office department.
- The number of active employees is greater than those who are no longer working there.
- The production department has the most employees while executive office has the least. 

---

### BUSINESS ANALYSIS

#### a. Salary per Department

The average salary per department shows that the Executive office has the highest average while the least is production. The executive office has an average of 250000 which is the highest salary. Most people work in the production department which has the lowest average salary.

#### b. Employment Status

There are three categories of employment status: active, voluntarily terminated and terminated for cause. The highest proportion of employees are active employees (66.6%), the least proportion has those terminated for cause (5.1%)  while (28.3%) of employees chose to quit. 

#### c. Salary levels between males and females

The organization has 176 female employees and 135 male employees. The median salary for females is lower than that for the males. Salaries of the female employees are concentrated between 50000-70000 with values above 80000 being outliers. Salaries of male employers are more spread with values above 110000 being outliers.

#### d. Recruitment source 

The company mostly recruits from Indeed and LinkedIn which comes second. Online web application is the least popular recruitment platform.

#### e. Diversity Job Fair

282 employees attended a diversity job fair while 29 did not attend

#### f. Engagement Survey across Departments

The production department has the employee with the lowest engagement survey score though it is an outlier in that department. The admin office has the highest median engagement survey score at 4.5. The Sales department has the lowest score that is not treated as an outlier, as well as the lowest median score as well.

#### g. Salary and Race

The company demographic includes people of 6 different races. Majority of the employees (187) are of the white race description.  Employees belonging to the Hispanic race (1 employee) have the highest average salary while those belonging to two or more races (11 employees) have the least average salary. 

#### f. Special Projects and Salary

There is no clear relationship between the two. This implies that a higher number of special projects done does not necessarily translate to a higher salary.

#### g. Marital Status and Salary

There are 5 categories of marital status: single, married, divorced, widowed, separated. Single employees have a slightly higher salary distribution as compared to married employees. Separated employees have the lowest salary distribution.

#### h. Managers

There are 5 managers who handle 22 employees each which is the highest number of employees under a manager. The board of directors handles the least number of employees (2).

---

### VISUALS

The dataset is visualized using different plots for different points of interest. The findings of the visualization include:

- Salary distribution is skewed to the left with most people earning between 50000-100000
- The production department has the most employees while the executive office has the least.
- Software Engineering department has the highest average performance score at 4.1 and the executive office has the least at 3.0
- The company experienced the highest termination rate between 2015-2017
- Male employees have a higher average salary as compared to the female employees
- Most of the employees fully meet the employment expectation. Performance score does not necessarily translate to higher salary.
- Correlation matrix shows that termination date and employment status ID have a high positive correlation while special projects count and department ID have a high negative correlation. Year of birth and Age have a perfect negative correlation.
- Production department had the highest termination rate, most of whom voluntarily left, as compared to other departments. Despite that ,the production department has the highest number of active employees.
- The highest number of absentee days is 20 by 27 employees. Most of the employees were absent for a maximum of 15 days.

---

### PCA

Principle Component Analysis is performed on the data in order to determine the most useful features that can be used in a Machine Learning model.

Plotting cumulative explained variance and the number of components revealed that:

- The components explain very little variance of the dataset on their own. The first two components explain about 30% of the variance in the data set which is low. A 90% variance is explained by 12 components of the dataset.
- Applied PCA with n=2 components to engagement, satisfaction and absences; the first two components explain about 70% of the variance.
- Scatter plots of the 2 dimensional df revealed that employees in the same department were grouped together as well as employees with the same performance score.

**K-Means Clustering**

Used the elbow method to find the most appropriate number of clusters

Before PCA: 

- Evaluating using the Silhouette Score:0.273 revealed that the clustering was inefficient.

After PCA:

- The Silhouette Score:0.195 shows a worse model. The model is not able to effectively capture the clusters in the data.

**Biplot of salary, absences, and engagement on the first two PCs**

Salary

It is represented by a straight line from the origin. This implies that employees that are on the right side of PC1 tend to have higher salaries as compared to those on the left side.

Salary has almost no relationship with PC2.

Engagement Survey

The arrow points in an upward direction from the origin. It contributes more to PC2 than it does PC1. Data points(employees) higher in PC2 are more engaged.

Absences

It contributes more to PC2 than it does to PC1 because it faces a downward direction from the origin. Employees on the lower PC2 have more instances of absenteeism. 

The angle between absences and engagement is close to 90degrees which means that the two are negatively correlated; higher engagement score translates to less absences and vice versa.

---

### SUMMARY 

Clustering and PCA are important when it comes to HR analysis. They help in employee segmentation into various clusters that help in identifying patterns and so they get to learn more about their employees. With such information, they are able to make informed decisions that meet the needs of the employees and the organization.

