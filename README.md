📄 README.md
# Textový analyzátor / Text Analyzer

## 📌 Popis projektu (CZ)

Tento projekt je jednoduchý **textový analyzátor** napsaný v jazyce **Python**.  
Umožňuje uživateli vybrat si text ze sady připravených textů a provést nad ním základní analýzu.

### ✨ Funkcionality
- Přihlášení uživatele pomocí jména a hesla  
  - Povolení přístupu jen pro registrované uživatele (`bob`, `ann`, `mike`, `liz`)  
- Výběr textu k analýze podle čísla  
- Analýza textu zahrnuje:  
  - Celkový počet slov  
  - Počet slov začínajících velkým písmenem  
  - Počet slov psaných VELKÝMI písmeny  
  - Počet slov psaných malými písmeny  
  - Počet čísel v textu  
  - Součet všech čísel  
- Generování **sloupcového grafu četností** podle délky slov  

### 🛠️ Technologie
- Python 3.x  
- Není potřeba žádná externí knihovna  

### ▶️ Spuštění
1. Naklonujte repozitář:
   ```bash
   git clone <url-repozitáře>
   cd textovy-analyzator


Spusťte aplikaci:

python main.py


Přihlaste se platným uživatelským jménem a heslem.

Vyberte číslo textu a zobrazí se výsledky analýzy.

📊 Ukázkový výstup
username: bob
password: 123
----------------------------------------
Welcome to the app, bob
We have 3 texts to be analyzed.
----------------------------------------
Enter a number btw. 1 and 3 to select: 1
----------------------------------------
There are 54 words in the selected text.
There are 11 titlecase words.
There are 1 uppercase words.
There are 38 lowercase words.
There are 4 numeric strings.
The sum of all the numbers 8540
----------------------------------------
LEN|  OCCURRENCES  |NR.
----------------------------------------
  2|**********     |10
  3|*****          |5
  4|***********    |11
  ...

📌 Project Description (EN)

This project is a simple Text Analyzer written in Python.
It allows the user to select a text from a prepared set and perform a basic analysis.

✨ Features

User login with username and password

Access only for registered users (bob, ann, mike, liz)

Choose a text by its index for analysis

Text analysis includes:

Total number of words

Number of titlecase words

Number of UPPERCASE words

Number of lowercase words

Number of numeric strings

Sum of all numeric values

Generates a bar chart of word length frequencies

🛠️ Technologies

Python 3.x

No external libraries required

▶️ Run the project

Clone the repository:

git clone <repository-url>
cd text-analyzer


Run the program:

python main.py


Log in with a valid username and password.

Select a text number to see the analysis results.

📊 Example Output
username: bob
password: 123
----------------------------------------
Welcome to the app, bob
We have 3 texts to be analyzed.
----------------------------------------
Enter a number btw. 1 and 3 to select: 1
----------------------------------------
There are 54 words in the selected text.
There are 11 titlecase words.
There are 1 uppercase words.
There are 38 lowercase words.
There are 4 numeric strings.
The sum of all the numbers 8540
----------------------------------------
LEN|  OCCURRENCES  |NR.
----------------------------------------
  2|**********     |10
  3|*****          |5
  4|***********    |11
  ...

## 👤 Autor
- Jméno: Adam Seifert  
- Kontakt: seifert.promotion@gmail.com
- Projekt vznikl v rámci kurzu **Datový Analytik s Pythonem** od [Engeto](https://engeto.cz/)