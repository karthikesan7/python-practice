import math

def calculator():
    print("=" * 40)
    print("      Advanced Python Calculator")
    print("=" * 40)

    while True:
        print("\nAvailable Operations:")
        print("1. Addition (+)")
        print("2. Subtraction (-)")
        print("3. Multiplication (*)")
        print("4. Division (/)")
        print("5. Modulus (%)")
        print("6. Power (**)")
        print("7. Floor Division (//)")
        print("8. Square Root (sqrt)")
        print("9. Exit")

        choice = input("\nEnter your choice (1-9): ")

        if choice == "9":
            print("Thank you for using the calculator!")
            break

        elif choice == "8":
            num = float(input("Enter a number: "))
            if num < 0:
                print("Error: Cannot calculate the square root of a negative number.")
            else:
                print(f"√{num} = {math.sqrt(num)}")

        elif choice in ["1", "2", "3", "4", "5", "6", "7"]:
            num1 = float(input("Enter first number: "))
            num2 = float(input("Enter second number: "))

            if choice == "1":
                print(f"Result = {num1 + num2}")

            elif choice == "2":
                print(f"Result = {num1 - num2}")

            elif choice == "3":
                print(f"Result = {num1 * num2}")

            elif choice == "4":
                if num2 == 0:
                    print("Error: Division by zero is not allowed.")
                else:
                    print(f"Result = {num1 / num2}")

            elif choice == "5":
                if num2 == 0:
                    print("Error: Modulus by zero is not allowed.")
                else:
                    print(f"Result = {num1 % num2}")

            elif choice == "6":
                print(f"Result = {num1 ** num2}")

            elif choice == "7":
                if num2 == 0:
                    print("Error: Floor division by zero is not allowed.")
                else:
                    print(f"Result = {num1 // num2}")

        else:
            print("Invalid choice! Please enter a number between 1 and 9.")

if __name__ == "__main__":
    calculator()
