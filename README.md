# Temperature Converter in C

A command-line program that converts a single temperature between Celsius and Fahrenheit. Choose a direction from the menu, enter a positive, negative, or decimal value, and the program displays the result to two decimal places.

The program uses `if–else` statements to select the formula and a type cast to keep the fractional part of the conversion factor.

| Choice | Conversion | Formula |
| --- | --- | --- |
| 1 | Celsius to Fahrenheit | °F = (°C × 9/5) + 32 |
| 2 | Fahrenheit to Celsius | °C = (°F − 32) × 5/9 |

## Compile and run

Open a terminal in the folder containing `temperature_converter.c`. In VS Code, choose **Terminal → New Terminal**.

### macOS or Linux

With GCC installed, run these commands. On macOS, you can replace `gcc` with `clang`.

```sh
gcc -std=c11 -Wall -Wextra temperature_converter.c -o converter
./converter
```

### Windows PowerShell

With GCC installed and available on your PATH, run these commands.

```powershell
gcc -std=c11 -Wall -Wextra temperature_converter.c -o converter.exe
.\converter.exe
```

Enter `1` or `2` and press Enter. Type the temperature without units and press Enter again. To try another value, repeat the run command. Recompile only after editing the source code.

## Sample runs

### 1. Celsius to Fahrenheit

Choosing `1` and entering `37.5` °C gives **99.50 °F**.

```text
Temperature in Fahrenheit = 99.50
```

![Terminal showing the conversion of 37.5 °C to 99.50 °F](screenshots/celsius.png)

### 2. Fahrenheit to Celsius

Choosing `2` and entering `86` °F gives **30.00 °C**.

```text
Temperature in Celsius = 30.00
```

![Terminal showing the conversion of 86 °F to 30.00 °C](screenshots/fahrenheit.png)

### 3. Invalid menu choice

Entering `abc` at the menu prompt ends the run with the following message.

```text
Invalid choice
```

![Terminal showing Invalid choice after entering abc](screenshots/invalid.png)

## Team members

- LEENASRI M
- THANUSRI K
- SWATHIKA T
- PRIYA NETHRA S G

**Bannari Amman Institute of Technology**  
Department of Artificial Intelligence and Data Science  
26GE005 · Problem Solving Using C · Mini Project
