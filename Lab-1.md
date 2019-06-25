# BIG DATA PROGRAMMING 
## LAB ASSIGNMENT 1

## NAME : RAJESHWARI CHOLLETI
## CLASS ID : 05
***
### Question1:
**Map Reduce Algorithm to find common friends**
Here we are given an input which contains the list of friends for each user in facebook. The output file should contain the mutual friends list for each combination of the users

### Code
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q1/P4-code.PNG)
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q1/p5-code.PNG)
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q1/p6-code.PNG)

### Jar File
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q1/p1-jar.PNG)

### Input File
**We create a folder for input in hdfs and upload the input file. I has details of the friends list for each user**
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q1/p2-input.PNG)

### Output File
**After we execute the Program we will we observing the output in Hue.Here we can see Mutual friends between any two users**
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q1/p3-output.PNG)

***
### Question2:
** Counting and Summing**

### Code
**Here we have multiple files as input and in each file there is number of occurrences of each symbol.We have a combiner  phase and Reducer phase where we get maximum value for each symbol**
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q2/p1.PNG)
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q2/p2.PNG)


### Jar
**Here we will upload the Jar file same as question1**
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q2/p6-jar.PNG)

### Input File
**Here we upload two input files.Each file has a list of symbols and number of occurrences of each symbol.**
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q2/p4-input.PNG)
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q2/p5-input.PNG)

### Output File
**Here, In the output file we observe list of symbols and there maximum number of occurrences**
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q2/p3.PNG)

***
### Question3
** Run Hive and Solr commands on selected Data set**

### HIVE
**Here initially I created a table and loaded the CSV file into this table.I then run the queries on this table.I have used the Super_hero data set**
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q3/p2.PNG)
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q3/p3.PNG)
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q3/p1.PNG)

**Query1**
Query to find the Tiny Super Heroes who are having small height 
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q3/q1.PNG)

**Query2**
Super hero with Blond hair 
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q3/q2.PNG)

**Query3**
Publisher with highest movies
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q3/q3.1.PNG)
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q3/q3.2.PNG)

**Query4**
Number of people in each race
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q3/q4.1.PNG)
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q3/q4.2.PNG)

**Query5**
Order according to the alignment. 
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q3/q5.PNG)

**Query6**
Count of people with different type of White Skin
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q3/q6.PNG)

**Query7**
Number of people with Black skin
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q3/q7.PNG)

**Query8**
Number people according to EyeColor
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q3/q8.1.PNG)
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q3/q8.2.PNG)

**Query9**
Name and Gender details when the race is Human.
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q3/q9.PNG)

***
### SOLR
**Here we need to follow the steps similar to the ICP6 and edit the Schema.xml according to our requirement** 
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q4/p1.PNG)

### Query1
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q4/Q1.PNG)

### Query2
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q4/Q2.PNG)

### Query3
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q4/Q3.PNG)

### Query4
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q4/Q4.PNG)

### Query5
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q4/Q5.PNG)

### Query6
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q4/Q6.PNG)

### Query7
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q4/Q7.PNG)

### Query8
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q4/Q8.PNG)

### Query9
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q4/Q9.PNG)

### Query10
![](https://github.com/RajeshwariCh/BigDataProgramming/blob/master/Lab1/Q4/Q10.PNG)







