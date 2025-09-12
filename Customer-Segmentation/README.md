## CUSTOMER SEGMENTATION PROJECT

This a customer segmentation project that uses: Mall Customers information and Online Retail Customers. The objective of the project is to cluster the Mall customers data into the most suitable clusters. The model uses K-means clustering and hierarchical clustering and compares the results. 

---

### EDA

Import the necessary libraries and explore the shape, unique values, summary statistics of numerical columns and categorical columns.

#### a. Mall Customers

- The mall customers dataset has 200 rows and 5 columns.
- Rename columns so that they are easier to work with, for example, "Spending Score (1-100)" to "SpendingScore"
- The spending score ranges from 1-100.
- There are more females than males.
- No missing values present.
- The mean Age is 38.85, mean AnnualIncome is 60.56 and mean SpendingScore is 50.20
- After grouping age to age groups: there are 38 young people (0-25), 84 middle aged(26-40), 61 adults(40-60) and 17 seniors(61-70).

#### b. Online Retail

- Online retail dataset has 541909 rows and 8 columns.
- Has information from customers spread across 38 countries with 4223 different products.
- The United Kingdom is the country with the highest number of purchases
- Missing values in Description and CustomerID column.
- Has negative values present in Quantity and UnitPrice which are filtered out

---

### DATA CLEANING AND FILTERING

#### a. Missing values

The retail dataset has missing values in Description and CustomerID. The CustomerID is a key column because it is a unique identifier for the customer is used is analysis to answer different questions. Missing values are dropped because they can't be substituted with anything else in this case.

#### b. Duplicate rows

The retail dataset has 5192 duplicated rows which are dropped. The mall customers dataset has no duplicated rows.

#### c. Filtering records

Records are filtered using the Age column which is used to exclude customers who are 18 and younger. 

#### d. Categorical columns. 

Bucket customers into categories based on quantiles using their level of spending. There are 4 quantiles which are :0-25, 26-50, 51-75, 76-100 and their spending habits are labelled as either: low, low-medium, medium-high, high spending customers

---

### AGGREGATION AND FEATURE ENGINEERING

This section answers aggregation questions and creates new features based on the data available.

Annual income is grouped by gender to obtain the sum and the mean income across gender. Male customers have a higher mean as compared to the female customers while female customers have higher sum as compared to the male. This happens because the female customers are many and their income has s higher spread as compared to the males thus a higher sum and lower mean.

When it comes to spending categories:

- Age

Customers in the low-medium category have a higher average age of 43.17 while those in the high spending category have the lowest average age. This implies that younger people spend more as compared to older people.

- Annual Income

High spenders and low spenders have an almost equal average income. However, customers in the high spenders category have a higher average income than those in the low spending category. This shows that spending habit is affected by different factors not just income.

- Spending Score

High spending customers have the highest average spending score while low spending customers have the lowest average spending score.

Income-age ratio column is created by dividing the income and the age. The mean ratio is 1.75, with a minimum of 0.28 and a maximum of 4.6.

Customer value is obtained from mean annual income and mean spending score. For any customer who has an annual income > average income **and** spending score > mean spending score, they are considered to be a high value customer. There are 48 high value customers

Aggregating spending score and gender reveals that female customers have a higher average spending score as compared to males. This shows that female customers spend more than male customers.

For the age groups and how they spend, the middle-aged 26-40 have the highest average spending score. The young people(0-25) come second followed by the seniors(61-70) and then adults (41-60) have the least average spending score. In all age age groups, the females have a higher average as compared to the males.

---

### VISUALS

Age Distribution

- The hist plot shows that age values range from 18-70 with most customers between 30-40yrs.

Average spending score and gender

- Females have a slightly higher average spending score as compared to males.

Annual income and Spending score

- There is a cluster of customers with an annual income of between 40-70 having a spending score of between 40-60. The other points cluster into 4 different segments. There are high income earners with high spending score while others have a low spending score and low income earners with high spending score and others with low spending score.

Spending score and age groups

- Adults have the least median score while middle-aged have the highest. The middle-aged have the smallest value of spending score as well as the largest.  which are outliers. Senior customers have scores that are <= 60 which implies that they don't spend much compared to the other age groups.

Correlation

- There is a high correlation between CustomerID with Annual income.

---

### DIMENSIONALITY REDUCTION

a. PCA

Applying PCA on two columns: Income and spending score, and plotting the explained variance shows that both components explain the same amount of variance (0.5)

PCA is applied on the scaled data using 2 components and a scatterplot visualizes the result. Data points are spread out across PC1 which has a higher scale than PC2. Thus PC1 explains more of the variance in the data. The scatterplot shows that there are 5 clusters with 4 at the corners and 1 in the middle. The clusters have males and females almost in equal measure which implies that other factors other than gender have more influence.

b. TSNE

TSNE is applied to scaled data with n_components=2 and scatterplot is used to show the 2D embeddings. It shows clearer clusters as compared to PCA. The data points are clustered together better and it is easier to tell the clusters.

---

### CLUSTERING AND EVALUATION

a. K-means clustering

For k=(2,11) and the elbow curve show that the most suitable k=6. At k=6, the silhouette score is the highest at 0.421. The scatterplot at k=6 shows the 6 distinct clusters. There is overlapping in some of the clusters; the pink and orange as well as grey and the green at the top. Data points are spread more across PC1 than PC2 implying that PC1 explains more variance in the data.


b. Hierarchical clustering

The dendogram shows the possible ways that the data can be clustered. Hierarchical clustering at k=6 has a silhouette score: 0.4036. Cluster 1 has the most data points (52) while cluster 3&5 have the least(22).

The silhouette score at k=6 is higher when using K-means clustering. Running K-means clustering at different random states does not show a difference in clustering patterns.