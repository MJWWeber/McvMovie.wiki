1)  The seed method creates the initial values in the database.

2)  Because otherwise it would try to create a duplicate record with the same information, and that would cause problems.  It would already exist if it had been created earlier, and then you merely want to update it.

3)  You must run the migration method Up to move forward and Down to move backward.