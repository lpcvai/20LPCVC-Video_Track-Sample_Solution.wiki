Welcome to the 2020-LPCVC-Referee wiki!

# Referee Workflow
![](https://raw.githubusercontent.com/lpcvai/2020-LPCVC-Referee/master/workflow.jpg?token=AIN7TWUS3ZPMPNXBG5HLZPS6NZR4Y)


# Levenstein Distance Script (LDCalc.py)
## **Usage**

Requirements can be found in requirements_Levenstein.txt

Import methods from LDCalc

`import LDCalc.py *`

`distanceCalc("realA.txt", "A.txt")`

Distance Calc method will take the ground truth answer text file as the first parameter and the generated answers text file as the second parameter and return the final score of the solution as a float.
## **Method**
The LDCalc.py script will take the answers given per question and evaluate the Levenstein distance between each word in the ground truth answers to each question and every word in the respective answers to each question from the generated answers. Then the Levenstein distance score for each word will be divided by word length to find the score to length ratio for each word. Lastly, the score to length ratios for every word in the answers will be averaged to give the final accuracy score of the generated answers. The final accuracy score will be an error float that will range from 0 to 1, 0 being a perfect set of generated answers, and 1 being a completely inaccurate set of generated answers.
## **Answer Format**
Answers must include all questions given and must also follow the format below:

MULTIPURPOSE: 137 TRAINED PERSONNEL ONLY; 137: TRAINED PERSONNEL ONLY MULTIPURPOSE; 132: MEN; MEN: 132

Questions are specified by the following colon, and answers are separated by semi-colons. All answers and questions are on one line in the .txt file.
## **Sample Output**
**Example Ground Truth Answer:**

10: Emergency Manager; 12: two

**Example Generated Answer:**

10: Emergency Emergency; 12: to

**Example Output from LDCalc.py:**

`The error of the solution is: 0.444444`