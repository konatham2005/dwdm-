# dwdm-

# Class scores
classA <- c(76, 35, 47, 64, 95, 66, 89, 36, 8476, 35, 47, 64, 95, 66, 89, 36, 84)
classB <- c(51, 56, 84, 60, 59, 70, 63, 66, 5051, 56, 84, 60, 59, 70, 63, 66, 50)

# Mean
meanA <- mean(classA)
meanB <- mean(classB)

# Median
medianA <- median(classA)
medianB <- median(classB)

# Range
rangeA <- diff(range(classA))
rangeB <- diff(range(classB))

# Print results
cat("Class A - Mean:", meanA, " Median:", medianA, " Range:", rangeA, "\n")
cat("Class B - Mean:", meanB, " Median:", medianB, " Range:", rangeB, "\n")







Equal-Frequency (Equi-depth)
split(x, cut(seq_along(x), 3, labels=FALSE))



Equal-Width
split(x, cut(x, 3, include.lowest=TRUE))



Clustering (k = 3)
split(x, kmeans(x, 3)$cluster)



x <- c(100,70,60,90,90)
(x - mean(x)) / sd(x)
✅ This directly gives the Z-score output using


min max
x <- c(200,300,400,600,1000)
(x - min(x)) / (max(x) - min(x))


Z-score
x <- c(200,300,400,600,1000)
(x - mean(x)) / mean(abs(x - mean(x)))


Normalization by Decimal Scaling
x <- c(200,300,400,600,1000)
x / 10^4



LOAD DATASET

d <- read.csv("diabetes.csv")
plot(d$Age, d$BloodPressure)
b <- aggregate(BloodPressure ~ Age, d, mean)
barplot(b$BloodPressure, names.arg=b$Age)



Q1 AND Q3
x <- c(13,15,16,16,19,20,20,21,22,22,25,25,25,25,30,33,33,35,35,35,35,36,40,45,46,52,70)
quantile(x, c(0.25, 0.75))



# Data
age <- c(23,23,27,27,39,41,47,49,50,52,54,54,56,57,58,58,60,61)
fat <- c(9.5,26.5,7.8,17.8,31.4,25.9,27.4,27.2,31.2,34.6,42.5,28.8,33.4,30.2,34.1,32.9,41.2,35.7)

# Mean, Median, SD
cat("Age:", mean(age), median(age), sd(age), "\n")
cat("%Fat:", mean(fat), median(fat), sd(fat), "\n")

# Boxplots
boxplot(age, fat, names=c("Age","%Fat"), main="Boxplots")

# Scatter plot
plot(age, fat, main="Age vs %Fat", xlab="Age", ylab="%Fat", pch=19)

# Q-Q plots
par(mfrow=c(1,2))
qqnorm(age); qqline(age, col="red")
qqnorm(fat); qqline(fat, col="red")



# Age data
age <- c(23,23,27,27,39,41,47,49,50,52,54,54,56,57,58,58,60,61)
x <- 35

# (i) Min–Max normalization [0,1]
minmax <- (x - min(age)) / (max(age) - min(age))

# (ii) Z-score normalization (SD given = 12.94)
zscore <- (x - mean(age)) / 12.94

# (iii) Decimal scaling normalization
decimal <- x / 100

minmax
zscore
decimal




c) Z-score using Mean Absolute Deviation (MAD)
mad_val <- mean(abs(x - mean(x)))
z_mad <- (x - mean(x)) / mad_val


