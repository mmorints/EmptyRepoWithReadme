![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## PasswordGenerator.java Documentation and Pseudocode

**1. Overview:** 

This Java program generates a random password of a specified length. The user inputs the desired length, and the program constructs a password using a set of characters (uppercase letters, lowercase letters, digits, and special symbols).

**2. Package/Module Name:**  `default` (no explicit package declared)

**3. Class/File Name:** `PasswordGenerator.java`

**4. Detailed Documentation:**

* **Method: `main(String[] args)`**
    - **Description:** This is the entry point of the program. It prompts the user for the desired password length, generates a random password based on that input, and displays the generated password.
    - **Parameters:** 
        - `args`: An array of strings representing command-line arguments (not used in this code).
    - **Return Values:** None (void method)
    - **Important Logic:**
        1.  Prompts the user to enter the desired password length using a `Scanner` object and stores it in the `length` variable.
        2. Defines a string `characters` containing all possible characters for the password.
        3. Initializes an empty `StringBuilder` object named `password`.
        4. Uses a `Random` object to generate random indices within the range of `characters`.
        5. Appends each character at the generated index from `characters` to the `password` StringBuilder.
        6. Prints the generated password stored in the `password` StringBuilder to the console.

**5. Pseudocode:**


```
// Method: main(String[] args)
  1. Initialize Scanner object 'scanner' to read user input from console.
  2. Initialize Random object 'random' for generating random numbers.
  3. Display welcome message "=== GENERATOR HASEŁ ===". 
  4. Prompt the user to enter the desired password length using 'scanner'.
     - Read the user input as a string and store it in 'length' variable.
     - Validate 'length':
        - If 'length' is not a positive integer, display an error message and prompt the user again.
  5. Define a string 'characters' containing all possible characters for the password (uppercase letters, lowercase letters, digits, and special symbols).
  6. Initialize an empty StringBuilder object 'password'.
  7. Loop from 0 to 'length' (exclusive):
     - Generate a random index within the range of 'characters' length using 'random'.
     - Append the character at the generated index from 'characters' string to 'password' StringBuilder.
  8. Display the generated password stored in 'password' StringBuilder.

```



**6. Dependencies and Libraries:**

* **Java Standard Library:** The code relies on standard Java libraries for input/output (`Scanner`, `System.out`), random number generation (`Random`), and string manipulation (`StringBuilder`). 


Let me know if you have any other questions or need further clarification!