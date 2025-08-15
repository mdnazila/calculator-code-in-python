# calculator-code-in-python

import re

class Calculator:
    def __init__(self):
        self.valid_pattern = re.compile(r'^[0-9+\-*/%.^ ]+$')  # Allowed characters

    def process_input(self, user_input):
        """Process and evaluate the user input safely"""
        user_input = user_input.replace("^", "**")
        
        if not self.valid_pattern.match(user_input):
            return "Invalid input"
        
        try:
            result = eval(user_input)
            if isinstance(result, float) and result.is_integer():
                result = int(result)
            return f"Result: {result}"
        except ZeroDivisionError:
            return "Error: Division by zero"
        except:
            return "Invalid input"

def main():
    calc = Calculator()
    
    print("=== SIMPLE CALCULATOR ===")
    print("Available operations")
    print(" + (Addition) ")
    print(" - (Subtraction) ")
    print(" * (Multiplication) ")
    print(" / (Division) ")
    print(" % (Modulus) ")
    print(" ** (Power) ")
    print("\nType 'quit' to exit")
    print("-" * 30)
    
    while True:
        try:
            user_input = input("Enter calculation: ").strip()
            
            if len(user_input) > 20:
                print(f"Input length is {len(user_input)}, exceeds limit of 20. Try again.")
                continue
            
            if user_input.lower() in ['quit', 'exit']:
                print("Goodbye!")
                break
            
            result = calc.process_input(user_input)
            print(result)
            
        except KeyboardInterrupt:
            print("\nGoodbye!")
            break

if __name__ == "__main__":
    main()
