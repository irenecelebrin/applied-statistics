# NOTES

## Class 1 

### Learning outcomes 

- understand probabilistic (sthocastic) nature of the world 

- be able to source the packages and documentation to investigate specific issues

-  find appropriate solutions 

-  be able to perform a statistical test on a dataset 


### Assessment brief 

- create repo, ipynb file and agents.md and submit by Sep 30 
- work regularly on the assignment 
- 4 problems to showcase learning outcomes have been reached 

Final deadline: 20 December 

### Set up git repo and codespace / IDE 

Deadline to submit repo: 30 September 

Free to use codespaces / VS code / other IDEs 


## Class 2


### Agents 

AGENTS.md 

It's a context file you put in the root of your repo, it provides info to guide the work of your agents. 
They will check that the file has been like that since day 1 --> so peple are not just having agents make the stuff for them. 

### Readme 

- what the repo includes 
- Getting started/Requirements: software required to run the repo /how to get started 
- About the code: 
    - quick look: write about the notebook and what it includes, what the code does 
    - running the code 
- About the author: write about you (the author)

### executing cells 

- remember to restart the kernel and run everything to avoid errors in order of execition
- remember to commit final notebook with outputs (restart + run)


## Class 3 

### Video 1 - lady testing tea problem 

Very famous old problem. Described by Fisher, considered the father of moderns statistical testing. 
Also created the iris dataset. 
A lady says that she can taste wheter the tea or the milk was put first in the cup. 
uses hypothiesis and test and designs and experiment. and wants to find limitations. 
Uses Double blind experiment: person is blind and person gathering the data is also blind to avoid bias. --> introduces more randomness. 

### Video 2 - match comb 

Use python to simulate the experiment. 
Math is already of python standard library, nothing to install. 
random helps generate random numbers 
numpy to deal with data and pyplot to plot it

Consider **permitations** and **combinations**
considering the set {a,b,c}
**permutations**: permutation of a set is the ordering of its elements. abc, bac, cab, bca... 

**combinations** a selection of k elements from a set of size n. the same element cannot be selected twice. Order does not matter.
{a,b}, {a, c}, {b,c} are the possible combinatons. 

Create variable for total cups, cups with milk first and tea first. 

math.comb helps find the number of combinations where 4 cups of a total 8 can be picked

labels: 12345678

placeholeers _ (8 possibilities) _ (7 pos) _ (6 pos) _ (5 pos) 

for every possibility of 1st placeholders there are 7, 6, 5 other possibilities 

multiply: 8 * 7 * 6 * 5 = 1680 

more than 70 generated with math. Why? 

### Video 3 - counting combinations 

70 perfectly divides in 1680. 
1680/70 = 24 

different ordering of the same 4 numbers will account for a unit in 1680. 
it could be 4258 or 8254 or whatever. 
we don't care aboiut that. 
1680 are permutations --> how many different ways for ordering. 
70 are combinations. math.comb() 

you can use math.factorial to find permuations and combinations. and the changes of selecting randomly the cups of tea. 

There is only 1/70 chance to get the right answer. 

Look at factorial amd combinations. 

## Class 4 

### video 1: overlaps 

we set up the experiment. 6 cups, labelled with numbers. 

define all the possible combinations with itertools.combintions (import package in python) 

It does not count the combiations but provides all the combos. 
Why? the assumption is that each combination has the same probability. 

to reproduce this, you could use random.sample(labels, 4)
it takes a random sample of 4 from the lables provided. --> it picks from 1 or the 70 combinations. 

the combs are wrapped in a lis. normally the generator loads one item at the time not to load everything in memory. wrapping in thelist you load everything at the same time. 
The elements of the list look like lists but are tuples (immutable --> can't be manipulated). that's why they are in round brackets. 
why tuple? The computer likes immutable stuff --> it's more efficient with tuples. 

with random.sample() you get a list, not a tuple. 
you can sort a list, not a tuple. 
then you can turn in a set, which can store multiple things (graph brackets). A set does not have an order. 
why using a set? very efficient, you can combine them. you can do different operations. 
you can't add stuff to a set? 


**intersection**

once you have your list of combinations and the set of the random sample, 
you can use intersection. 
It produces the random combinations + the overlap between the random set and that combination. the size of the overlap + which ones. 

How many times is there an overlap of 0? 
somewhere there is a perfect overlap. 

What you need is the size of the overlap. 
How many 2s are there? how many 1s? how many 3s, how many 0s, how many perfect overlaps? 

### video 3: hypothesis testing. 

how do you compute the overlaps? 

print the overlap sizes. why is it meaningful? 
there is only 1 way to select the right comb and 1 of selecting the wrong. 
we can quantify also how wrong you can be. How common is it to have an overlap of 3? 

return unique value and counts: how many 0, 1 and 3 (16), 2(36), 4 (1)

there is a symmetry. 

plot in a bar chart. 
this is similar to a **discrete probability distribution**. 
this tells us how much error we are willing to accept in the experiment results. 

null hypothesis: lady has no special power. she is selecting the cups randomly. 

alternative hypothesis: she can tell the difference 

evidence: if the lady is picking randomly, she had huge probability not to succeed. probbaility is 1/70. 

the probability to selct 3 cups is 16/70 + 1/70. 

see error type 1 (false positive) or error type 2 (false negative = false null hypothesis)

chances of type 1 error is 1/70
chances of type 2 error is ?. 


### video 4: terminology 

results of the experiment: selecting the 4 cups (which 4 cups are selected)

the value you derive from the overlap is a number and you can look

**event** a specific combination. a probability is something you associate with ana event. 

**outcomes** the literal outcome: the 4 cups. We assume that the outcomes have equal probability. 

**Outcome**: lady picks 1,2,3,4
**event**: she gets two cups right. 
**Random variable**: n. of cups in the overlap 
**probability**: probability of an event happening 

Basic probability terminology. 

## Class 5 

### video 1 - probability distribution 

**normal distribution** 
50% of the possibilities fall between 25-74 (first and third quartile)

The curve comes up, goes flat and goes down. the slice is takes vertically, not horizontally. It tends to just up in situations where there is random stuff going on. 

### video 2: Binomial (flipping a coin)

import packages: numpy, matplotlib, scipy.stats, statsmodels 

Ask numpy to generate numbers randomly with binomial. Pseudo-random numbers --> not random, deterministic in reality. But whatever. 

read more on numpy.random.binomial: how many results, probability 
using ( means open interval, ] closed. 

Normally functions give the same value, with the same input. Not all functions work like that. For example the random function. 

### video 3: flipping 2 coins 

use the parameter size = output shape. Default is 1 (one single value is returned)

if you use 1000 it flips the coins 1000 times. 

create bar charts for the results. 

Now change the first number. from 1 to 2. Instad of 1 coin, 2 coins. flipped 1000 times. 

0 = 0 heads and 2 tails 
1 = 1 heads and 1 tail 
2 = 2 heads

if you plot this, you see normal distribution. 


## class 6 

### video 1 - Recap 

**Probability distribution** --> different proportions of each outcome (o heads, 1 or 2)

**Random variable** --> probabilistic variable, you don't know what it's gonna be. Called X or PI 

**Outcome** --> Result of the actual experiment: which values each come has 

**Operation** --> The operation following an outcome which derives the random variable 

**Event** --> A set of outcome. Only one happens, but but the event includes all 3 

### video 2: Individual outcomes 

Before we used numpy random binomial np.random.binomiam

n. of coins you wanna flip, probability of each, how many times you wanna generate results 

Alternative: show individual results. Tell numpty to do it. 
Third argument is a tuple (1000, 2) -- tuples cannot be changed, they are easier to process. --> give a list of 1000 with 2 col. 

The first is one experiment with 1 flip and 3 possibe outcomes, the second has two flips each with 2 possible outcomes. they make up 3 total outcomes. 

- You can get different results re-running the code. 
- we don't care about the order, but we do wanna keep track of which is which. 

This gives us a new view in the results and probabilities 

np.unique to see how many times each combination showed up. 
Unique will create a flat array and create a flat array, so you wanna compute across the axis 0 (rows)

unique values are not perfectly 250 each but similar 
01 is conted as different from 01, you need to combine them. 

you can plot them as they are but not that meaningful. 
it should be 3 otcomes, not 4 (actual outcomes)

bars will even out if you do thething 1 hundred thousand times. 

Importan being clear about outcomes, random variables, what you are actualluy measuring. 

### video 3: hundred coins 

Flip 100 coins. 
How many outcomes are possible? 101 different possible values. 
do a lot of experiments --> you wanna see all possible outcomes. 


If you run the function a hundred million times you still don't see all the possible outcomes. Is there a reason why some values are not showing up? is it random? --> that's why you need to run the experiment a n number of times. 

If you run the experiment a significant number of times, why you don't see some of them??

Plot the numbers --> it shows in the middle there is ~50/51 heads. the most number of outcomes in there, and moving away you get less and less. 

(advice: put tickts at 45 digrees or every 5) --> tidy up things, that's part of the job. 

50 is in the middle. the bar chart is symmetrical around it, although not perfect. Samse as the dice bar chart. 

What is the shape? the line is straight but to what degree? 


### video 4:normal distribution

The shape of the bar chart looks like a bell curve, definitely not a triangle. 

it start flat, goes up in a spike and than spikes down and slows down 

**NORMAL DISTRIBUTION** 

a couple of plots are associated with it, centred at differnt points. if they are taller that are narrower, if shorter, wider.

the **sigma** is the spread form zero. Higher sigma gives you a wider plot. 


**exp** = 2.71 

e to the power of that fraction. (see formula on wikipedia, normal distribution)

**mu** is a number like sigma. 

By default we will use the red line, so when x is 0, sigma is 1. --> default values. 

see in notebook how it was calculated using numpy. 

what you do: 
- you create the functin from the mathematical function to python with numpy. 
- you get a numpy array of x
- you calculate y using the function 
- you plot the data. 

Do it with the dice results. for y use the proportion, not the number or roll. 

## Class 7 

### Video 2 continuous distribution 

Experiment with normal distribution --> generate values with numpy.random.normal 

mu is the middle of the deistribution 
sigma is standard deviation 
if mu is zero, the  for proability density simplifies 

you can use np.random.normal specififying the center (default is 0), the size etc 

normal distribution is a continuous distribution, not discrete (like coin flipping)
so how to fit the probability curve into a continuous dataset? 

### video 3: histograms 

generate data with np.random.normal and big sample size 

create a blank plot and the values with a histogram. 
with discrete data you can just do a bar chart. 

Bins: values on the left is includes, on the right is not, except for the very last values. 


**sampling** if you have a lot og values, you can get sets of values and get the mean of each sample --> this reduces the size of your dataset. 

### video 4: testinig normal data 

once you have data, you wanna verify how it looks like. 2 methods 
1)  create a probability plot with stats package. 

Ordered values vs theoretical values --> real values and values expected by normal distribution. 
if you are seeing more values earlier than center or after, the dots and the line do not align. 
It tells you how close to normal distribution the values are. 

2) shapiro wilke test 
tests the null hypothesis that data are normally distributed. 
final score is 0 to 1. 
sometimes it's rejected and you can justify the distribution with statistical test


another thing: whst is the probablily of the area under the curve and a total area. 
probability is higher in the center. how to calculate the area? with integration. 
you can use numpy and stats 

there are fixed values for the area based on the standard deviation. see graph in wikipedia page for normaò distribution 

with 3 standard deviations you cover around 99% of the values. 


## class 8 
### video 1: Regression 

see Regression notebook. 

create arrays to define 2 points. plot them. you can plot the points, a line, a dotted line etc 

'ro' --> red big dots 
r. --> red small dots 

then you can draw a line between the points and the line before and after the points, assuming that the trend is the same

machine learning is about having data and figuring out a theory, for statistics you have a theory and then use data to prove it 
you need to know the data before investigating it and doing hypothesis testing. 
how you collect the data and set up the experiment is super meaninful. if you already know what you are providong, you can retrofit the data. 

### video 2 without error 

regression notebook 

get the equation of the line with slope and intercept 
you can view y values and x values if you want 
plot the dots --> they result in a line

use np.polyfit to do regression for us.
it will calculate the relationship between x and y (slope and intercept)
you can ask the polyfit function which kind of relationship you want: 
-1 is linear
-2 is curve
-3 is sigmoid

polyfit is reverse engineering the relation between x and y from the data points, to find the equation

### video 3: lines with error

use the equation and introduce some error values creating them 

then use polyfit to produce the values from those noisy datasets 
fit the data with the best regression line.

### video 4: higher powers 

you can calculate the mean values for each dataset
then subtract it to each data point 
this way the data is centered around 0 
then you calculate again the intercept and slope

if you notice that the values donàt really show a straight pattern, you can change the polyfit function and change the relationship from 1 to 2 

give two variables, how do you decide what is the right curve value? 

usually you wanna find the lowest possible power of x that will allow you the smallest margin 


### video 5: machine learning 

Multiple linear regression 
--> best way to fit a line. 

polyfit: take the best distance from each individual point. 

how do you justify your line: 
you take the x values and the predicted y values. you try to minimize that distance between the points and the line. 
with this you get an equation thata helps you predict future y values. 

get the distance of all values from the line and try to minize that. 
you square that value and minimize that 

another way of doing that is machine learning
--> tune the parameters to minimize the error between real value and predicted value. 

you split the data in training and testing. 
you create a model and train it with the x (variables) and y target
then you test it predicting the targets for new variables. 
you use mean square error to measure performance. 

you can use it or not in the assessment. 
regression with polyfit or machine learning. 



## class 9 

### video 1: t-tests

import numpy, scipy.statas, matplotlib, seaborne

why a t-test? 

create arrays 
and plot 2 normal distributions. 
calculate them in the plotting functions with stats.norm.pdf

norm.pdf params: array of values, ccenter, standard deviation

3 types of t-tests: 

- independednt samples: 2 groups are or not distinct, you wanna detect similarities. Example: dog and cat heart rate
- paired t-test: values before and after introducing a variable. example: people blood pressure with or without medications. Each value in group 1 is paired with group 3 
- 1 sample t test to test one assumption 

all the values you are drawing from is the the population. Population: the distribution of values, i.e. the curve.  

## video 2: t-test plots 

every nrmal dist has 2 params: mu (mean), standard deviation (spread, variance) 

often with t tests we assume sd is equal but it's not always true. 

generate 2 random normal samples. 

the histogram highlights the 2 distrubution + the overlap between the two arrays. 
be careful with the bins, that can affet representation. 

seaborn offers stripplot, taking sample A and B and shoeing the distribution across the y axis 

the parameter gitter puts the dots horizontally so they don't overlap too much 

same as a boxplot. boxplot is more informative because it highlights median, 1 and 3 quartile (25th and 75 percentile) + whiskers (?) are pulled to 1.5 times th size of the box, then they are limited to the furthest data point between that and the box. the rest of values are outliers. 

all these are visual evidence of the differences between the groups. 

### video 3: t tests (independent sample)

in general for tests you need sets of same size 

the software can't know which data you have, it does not know if groups are dependent or independent. There are a lot of tecniques, you need to chose the right one. 

stats.ttest_ind() 

equal_var = True --> samples are qual (variance) ?? 
man_policy if values are missing from either array 
alternative = 'teo-sided' --> if you are asking wether the arrays are different ? 

result is 3 values: 
- statistic, the actual calculation 
- p values, the most interesting 
- df --> the amount of freedom involved in the calcultions, how many of the values were used? 

*p-value* 
null hypothesis is that values are equal --> same mean 
how likely is it that the statistics value occurs, based on the null hypothesis 
--> the chances that the populations are the same and have the same mean 
alternative hypothesis: the populations are not equal 

p-value is evidence that it's unlikely that the populations are the same 

**One sample t-test** 

you have only group a, you plot, you calculate with the mean you think it has 
you get the chance of the sample having that mean 

**paired sample** 

you set the normal distribution of group a, create group b from group a 
ttest_rel 
ttest_lsam 

before doing ttests, you need to confirm your assumption that the data is actually a normal distribution with a histogram. 

## class 10 

### video 1: anova 

used to variable analysis 

import numpy, matplotlib, scipy.stats for the math, pandas for dataframes (fed in scipystats), itertools for combinations 

**anova** is better at ttests in situations where you have more than 2 samples. 

- generate 3 samples --> assume one or different normal distributions 
- do a histogram of the samples to verify normal distribution (if you sre not sure). apha param helps with transparency and supraimposition. it might be useful to set bins and use the same across samples 

BEFORE WITH T TESTS 
-run test before 2 samples, get statistic and p value 
- then you can compre sample a and c, and b and c 
--> several tests 
--> if you have 3 samples or 2+, the number of tests you need to do increases consistently.


**n Samples**

for 4 samples, we can do 6 t tests 

--> you can use math.comb to compute the combinations == the number of t tests you need to perform. the more samples, the more tests 

**type I errors**: False positive  
set alpha: max p value 
the functions runs the test on the samples with the same paramteters 
return true if the null hypothesis could be confirmed. 
??

if the alpha is 0.05 (1/20) you will get some cases where the null hyothesis is rejected, even when that is true. 
Sometimes the null hypothesis is not true, but you still get some trues. 
changing the alpha decides what is worse, a false positive or a false negative? based on that, you will end up misclassifying some values. 
--> what is the experiment doing? how is it useful? 
for example medicine uses lower alphas 

- simluate 3 t tests on the 3 valuables. 
- with alpha levels of 0.05, the rejections are 1100
--> those 3 t tests are not fully independent of each other. maybe only some samples are whacked, not all of them. 

**7 simultaneous tests** 
- create arrays with 2d np array 
- create combinations with math.comb 
- calculate rejections for 100000 times 
--> 4358 / 10000 have rejections (mistake) --> it is very commonn that when doing an experiment to collect as much data as possible and retrofit the statistical. 
--> super common to do t tests and get palse positives. this is because the alpha is 0.05. 

--> before you get the data, you decide what your calculations will be. You collect the data, and then prove the null hypothesis. 

**video 3**: ANOVA

aetrd statistics. paper on anova in SBSS, not python. 
All the explanation is good 

- run a test across exmployees for a training, consider 3 groups of exmployees with different skills. 
10 people, number is time taken to do a test 
- hypothesis is that the 3 means are equal 

- samples are independent. Ask pandas to descrive the arrays. 

- calculate statistics and p value across the 3 samples. 
- the null hypothesis is not rejected (p value 0.25%)

only one statistical test is run across all samples and only 1 p value is calculated. 
when rejected the hypothesis, you don't know how many samples are very different, or if all. all you might know is that 1 sample is very different. 

- you can do a tukey test stats.hukey.hsd. 
It gives all different statistics and p-values across combinations. 
--> some sample are different, but 1 and 2 are not different (p value is 0.9)
--> no difference in intermediate / advanced, significant different for intermediate and the others 

--> there are 2 ways to present the data. 
3 colums (3 variables) for level + time value in the cells --> how pandas represents it 
--> statistical correct representation: level + time 










