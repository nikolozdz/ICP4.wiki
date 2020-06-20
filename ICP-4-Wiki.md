# ICP 4 - Correlation and Accuracy
## In this ICP we had to find a correlation between sex and survival rate and for task 2 and 3 we had to use two ML algorithms to figure out accuracy of guessing glass type.
#

***

## Task 1 - Correlation between sex and survival

### I used pandas for every task to read data and sklearn library to train it. For this task, I trained data on the survived column, mapped gender as integer types, and then used .corr() method to calculate the correlation which was above 50% which means we cannot drop the sex. Note: In Titanic first people who left the boat were women and children. 
![](https://github.com/nikolozdz/ICP4/blob/master/documentation/task%201.png?raw=true)


***



## Task 2 and 3 - Accuracy

### In this task we had to train the data and predict the accuracy of our models with two different method one using Naive Bayes - GaussianNB and other with SVM method. So I am doing similar steps which I did in Task 1 - Training the Type column and fitting them to the models. Below are the results of what accuracy I got by doing so.

## Task 2 results
![](https://github.com/nikolozdz/ICP4/blob/master/documentation/task%202.png?raw=true)

### Accuracy I got in this model is 31% 

## Task 3 results
![](https://github.com/nikolozdz/ICP4/blob/master/documentation/task%203.png?raw=true)

### Accuracy I got in this model is 58% which is higher than the previous one.

***

# Summary

## In this ICP I learned a little bit about classification, how to use pandas, sckitlearn, and how to predict something from known Data using ML. 