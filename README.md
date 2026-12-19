# CGPA Calculator in C++

## Project Description
The CGPA Calculator is a simple C++ console-based application that calculates a student's Semester GPA and Overall CGPA.

It takes the number of courses, grade points, and credit hours as input. It also considers previous completed credits and previous CGPA to calculate the overall CGPA.

## Features
- Enter the number of courses.
- Enter grade points for each course (0–10).
- Enter credit hours for each course.
- Calculate Semester GPA.
- Calculate Overall CGPA.
- Display individual course details.
- Validate user inputs.
- Display results up to 2 decimal places.

## Technologies Used
- Programming Language: C++
- Header Files: iostream, iomanip, vector, limits
- Compiler: GCC / Code::Blocks / Visual Studio

## Formula

### Semester GPA
Semester GPA = Total Grade Points / Total Credits

### Overall CGPA
Overall CGPA = (Previous CGPA × Previous Credits + Current Semester Grade Points) / (Previous Credits + Current Semester Credits)

## How to Run the Project

1. Download or clone this project.
2. Open the `CGPA_Calculator.cpp` file in a C++ compiler.
3. Compile and run the program.
4. Enter the required course details.
5. Enter previous completed credits and previous CGPA.
6. View your Semester GPA and Overall CGPA.

## Sample Input
```text
Enter number of courses: 3

Course 1
Enter grade points (0-10): 9
Enter credit hours: 4

Course 2
Enter grade points (0-10): 8
Enter credit hours: 3

Course 3
Enter grade points (0-10): 10
Enter credit hours: 2

Enter previous completed credits: 20
Enter previous CGPA: 8.5
```

## Sample Output
```text
===== COURSE DETAILS =====
Course 1 | Grade: 9.00 | Credits: 4.00
Course 2 | Grade: 8.00 | Credits: 3.00
Course 3 | Grade: 10.00 | Credits: 2.00

===== FINAL RESULT =====
Total Credits: 9.00
Total Grade Points: 78.00
Semester GPA: 8.67
Overall CGPA: 8.55
```

## Author
C++ Programming Project at a intern 


