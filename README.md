# utility-toolkit
print("=" * 20)
print("UTILITY TOOLKIT")
print("=" * 20)
# 1. EMI CALCULATOR
# ==============================

def emi_calculator(principal, annual_rate, tenure_years):
    monthly_rate = annual_rate / (12 * 100)
    months = tenure_years * 12

    emi = (principal * monthly_rate * (1 + monthly_rate) ** months) / \
          ((1 + monthly_rate) ** months - 1)

    print("\n----- EMI DETAILS -----")
    print(f"Loan Amount : ₹{principal:.2f}")
    print(f"Interest Rate : {annual_rate}%")
    print(f"Tenure : {tenure_years} years")
    print(f"Monthly EMI : ₹{emi:.2f}")

print("\n" + "=" * 20)                  
print("EMI CALCULATOR")
print("=" * 20)

def tax_calculator(income):
    tax = 0

    if income <= 250000:
        tax = 0

    elif income <= 500000:
        tax = (income - 250000) * 0.05

    elif income <= 1000000:
        tax = (250000 * 0.05) + (income - 500000) * 0.20

    else:
        tax = (250000 * 0.05) + (500000 * 0.20) + \
              (income - 1000000) * 0.30

    print("\n----- TAX DETAILS -----")
    print(f"Annual Income : ₹{income:.2f}")
    print(f"Tax Payable : ₹{tax:.2f}")
    print(f"Income After Tax : ₹{income - tax:.2f}")

print("\n" + "=" * 20)
print("ATTENDANCE CALCULATOR")
print("=" * 20)

def attendance_calculator(attended, total, target=75):
    percentage = (attended / total) * 100

    print("\n----- ATTENDANCE DETAILS -----")
    print(f"Classes Attended : {attended}")
    print(f"Total Classes : {total}")
    print(f"Attendance Percentage : {percentage:.2f}%")

    if percentage >= target:
        print("Requirement Met ✅")

    else:
        extra_classes = 0
        a = attended
        t = total

        while (a / t) * 100 < target:
            a += 1
            t += 1
            extra_classes += 1

        print("Requirement Not Met ❌")
        print(f"Classes Needed to Reach {target}% : {extra_classes}")

print("\n" + "=" * 20)                      
print("MAIN MENU")
print("=" * 20)

while True:
    print("\n===== UTILITY TOOLKIT =====")
    print("1. EMI Calculator")
    print("2. Tax Calculator")
    print("3. Attendance Calculator")
    print("4. Exit")

    choice = int(input("Enter your choice: "))

    if choice == 1:
        principal = float(input("Enter Loan Amount: "))
        rate = float(input("Enter Annual Interest Rate (%): "))
        tenure = int(input("Enter Tenure (Years): "))
        emi_calculator(principal, rate, tenure)

    elif choice == 2:
        income = float(input("Enter Annual Income: "))
        tax_calculator(income)

    elif choice == 3:
        attended = int(input("Enter Classes Attended: "))
        total = int(input("Enter Total Classes: "))
        attendance_calculator(attended, total)

    elif choice == 4:
        print("Thank You!")
        break

    else:
        print("Invalid Choice!")
