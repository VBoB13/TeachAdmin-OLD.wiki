# Homerooms
## ListView
Obviously, the HomeRoom model is also having its own ListView in which, to no surprise, _**all of the current teacher's homerooms** are listed_.
Each HomeRoom in this list will be a _**link** to its **DetailView**_.

## DetailView
Each HomeRoom's DetailView is going to have the following things displayed:
1. HomeRoom's assigned Subjects, for which
    - **Avg. scores**
    - **Median scores** and
    - **Std. deviations** will be displayed
2. All of the current HomeRoom's students (each student will be a link to that one Student's DetailView)
    - This will have some sort of **hint** on it saying that _the student has **one or more scores that fall below 2 std. deviations below avg.**_ on any one subject assigned to the current HomeRoom