def getName():
    studentName = input("Enter student's name: ").strip() 
    while not studentName: 
        print("Error: Name cannot be empty. Please try again.") 
        studentName = input("Enter student's name: ").strip()

    grades_credits = []  
    print("Enter grades and credits for each subject (type 'done' to finish):")
    
    while True: 
        grade_input = input("Enter grade: ").strip() 
        if grade_input.lower() == 'done':  
            break
        try:
            grade = float(grade_input)
            if grade < 0:  
                print("Error: Grade must be a valid number greater than or equal to 0.")
            else:  
                while True:  
                    credit_input = input("Enter credit: ").strip()
                    try:
                        credit = int(credit_input)
                        if credit <= 0:  
                            print("Error: Credit must be a positive integer.")
                        else:
                            grades_credits.append((grade, credit))  
                            break
                    except ValueError:  
                        print("Error: Please enter an integer for credit.")
        except ValueError:  
            print("Error: Please enter a valid number for grade.")

    print(f"Grades and credits information for {studentName}:")
    for index, (grade, credit) in enumerate(grades_credits, start=1):
        print(f"Subject {index}: Grade: {grade}, Credit: {credit}")
    
    gpa = calculate_GPA(grades_credits)
    print(f"GPA of {studentName} is: {gpa:.2f}")
    writeResult(studentName, gpa)

def calculate_GPA(grades_credits):
    total_points = 0
    total_credits = 0
    
    for grade, credit in grades_credits:
        total_points += grade * credit  # total points = grade * credit
        total_credits += credit  # total credits
    
    if total_credits == 0:  # avoid division by zero
        return 0
    
    gpa = total_points / total_credits  # GPA = total points / total credits
    return gpa 

def writeResult(studentName, gpa):
    with open("gpa_results.txt", "a", encoding="utf-8") as file:  
        file.write(f"Student: {studentName}, GPA: {gpa:.2f}\n")
        print(f"Results have been saved to the file 'gpa_results.txt'.")  

getName() 
