# Coffee Machine

A small terminal-based coffee machine simulator written in Python. The program accepts drink orders (espresso, latte, cappuccino), processes coin input, checks resources, and dispenses drinks while tracking profit.

## Features
- Three drinks: espresso, latte, cappuccino
- Ingredient/resource tracking (water, milk, coffee)
- Coin-based payment (quarters, dimes, nickels, pennies)
- "report" command to print current resources and profit
- "off" command to turn the machine off

## Prerequisites
- Python 3.6+

## Run (Windows - cmd.exe)
Open a command prompt, change to the project directory and run:

```cmd
python main.py
```

If you have multiple Python versions installed you can also use:
```cmd
py main.py
```

## Usage
- When prompted, enter one of: `espresso`, `latte`, `cappuccino`.
- To see the machine status enter: `report`.
- To turn the machine off enter: `off`.
- When paying, the program will ask for number of quarters, dimes, nickels, and pennies. Enter integers (e.g. `3`).

Example session:
```
What would you like? (espresso/latte/cappuccino): latte
Please insert coins.
How many quarters? 10
How many dimes? 0
How many nickles? 0
How many pennies? 0
Here is 0.0 dollars in change.
Here is your coffee latte.
```

## Expected behavior
- The machine checks whether there are enough resources for the requested drink.
- If resources are sufficient it asks for coins, calculates payment and change, updates profit, and deducts used ingredients.
- If payment is insufficient, the machine refunds the money (prints a message) and does not make the drink.

## Known issues and suggestions (observed in current `main.py`)
- The resource check uses `>=` which will block orders when ingredient amount is exactly equal to the needed amount; it should use `>` for the shortage check.
- The `report` printing currently uses nested double quotes inside f-strings which will raise a SyntaxError. Example: `print(f"Water: {resources["water"]}ml")`. This needs fixing (use single quotes inside or different quoting approach).
- `process_coins()` uses `int(input(...))` and will crash if the user enters a non-integer or leaves input blank. Consider using `int()` with error handling or `try/except`.
- Some user-facing messages can be clearer (for example the insufficient-money message prints the numeric amount instead of a helpful string).

If you'd like, I can apply these fixes to `main.py` in a follow-up change.

## Contribution and next steps
- If you want the program to be more robust, I can:
  - Fix the resource check and the report f-strings.
  - Add input validation for coin counts.
  - Add unit tests for core functions (resource check, coin processing, transaction handling).
  - Add command-line arguments for starting resources or a dev/test mode.

## License
This repository does not currently include a license file. Add one if you plan to share the project publicly.

---

If you'd like any specific additions to the README (badges, GIF demo, more examples, or the code fixes applied), tell me which and I'll update it.
