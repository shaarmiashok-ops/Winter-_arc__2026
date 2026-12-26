# Winter-_arc__2026
350 character 

# Part 1: Input
name = input("Your name: ")
marks = []

for i in range(1, 6):
    while True:
        mark = float(input(f"Marks for subject {i}: "))
        if 0 <= mark <= 100:
            marks.append(mark)
            break
        else:
            print("Enter marks between 0 and 100")

# Part 2: Calculation
total = sum(marks)
average = total / 5

if average >= 90:
    grade = "O"
elif average >= 75:
    grade = "A"
elif average >= 50:
    grade = "B"
else:
    grade = "Fail"

# Part 3: Result
print("Name:", name)
print("Total:", total)
print("Average:", average)
print("Grade:", grade)

