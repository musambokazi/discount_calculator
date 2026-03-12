# discount_calculator

Gemini said
Since you're learning to program, understanding the logic before writing the code is the best way to build a solid foundation. Think of a discount calculator as a simple decision-making machine.

Here is the step-by-step logic and the Python concepts you'll need to put it together.

1. The Logical Flow
Before touching the keyboard, you need to map out how data moves through your program.

Input: Ask the user for the original price and the discount percentage.

Validation (Optional but Good): Ensure the numbers aren't negative.

Calculation: * Find the "amount saved" by multiplying the price by the discount (as a decimal).

Subtract that "amount saved" from the original price to get the final total.

Output: Show the final price to the user in a readable format.

2. The Python "Building Blocks"
To turn that logic into a script, you'll use these four fundamental Python pillars:

A. Variables and Data Types
You need "buckets" to store your numbers. Since prices usually have decimals (like $19.99), you will use the float data type.

original_price

discount_percent

B. The input() Function
Everything the user types into Python comes in as text (a "string"). To do math, you must wrap your input in a float() conversion:

price = float(input("Enter price: "))

C. Mathematical Operators
You’ll use basic arithmetic. Remember that a percentage (like 20%) needs to be divided by 100 to be useful in an equation (0.20).

final_price=price−(price× 
100
discount
​
 )
D. F-Strings (Formatting)
When you print the result, you want it to look like money, not a long string of random decimals. Python uses f-strings to inject variables into text and round them to two decimal places:

print(f"Final price: ${final_price:.2f}")

3. Step-by-Step Implementation Guide
If you were to sit down and write this right now, follow these steps:

Initialize: Create a variable for the original price using input().

Initialize: Create a variable for the discount percentage using input().

Process: Create a new variable called discount_amount. Set it to (price * percent) / 100.

Process: Create a variable called final_price. Set it to price - discount_amount.

Display: Use a print() statement to tell the user their savings and their new total.

Pro-Tip for Students
Once you get the basic version working, try adding an if statement.

For example: "If the final price is over $100, give them an extra $5 off." This introduces conditional logic, which is where programming gets really powerful.

Would you like me to explain how that if statement logic would look, or would you prefer a breakdown of how to handle errors (like if a user types a letter instead of a number)?
