# Score-based Models
Since these will be shown in a list within either **Subject**s or **Lesson**s, these models will not have any ListView of their own.

## DetailView
This will simply show each individual score model's
1. General statistics of the score model:
    - **Avg.** score
    - **Median** score
    - **Std. deviation**
2. All students **_with** a score_ for the current score model and their respective
    - **High-score** as well as **avg. score** (format: [highscore (avg. score)])
    - These scores will be listed in a way so that it hints the teacher about whether the student is doing worse than the rest (e.g. needs assistance)
3. All students _**without** a score_ for the current score model