📝 Text Analyzer / Textový analyzátor
A command-line tool designed to process and analyze various text samples. It features a secure login system and provides detailed linguistic statistics including word-length distribution charts.

🇬🇧 English Version
🎯 Project Overview
This Text Analyzer allows users to perform statistical analysis on a set of predefined texts. The application validates user credentials and generates a comprehensive breakdown of word types and frequencies, including a custom text-based bar chart.

✨ Key Features
User Authentication: Secure access restricted to registered users (bob, ann, mike, liz).

Linguistic Statistics:

Total word count.

Count of Titlecase, UPPERCASE, and lowercase words.

Detection of numeric strings and their total sum.

Frequency Distribution: Generates a manual bar chart showing word occurrences by length.

Input Sanitization: Handles edge cases such as special characters and invalid numeric inputs.

🛠️ Tech Stack
Language: Python 3.x

Dependencies: Built using standard Python libraries (no external installation required).

🚀 How to Run
Clone the repository:

Bash

git clone <repository-url>
cd text-analyzer
Start the application:

Bash

python main.py
📊 Example Output
Plaintext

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
  2|********** |10
  3|***** |5
  4|*********** |11
🇨🇿 Česká verze
📌 Popis projektu
Tento textový analyzátor umožňuje uživateli analyzovat připravené sady textů. Program vyžaduje přihlášení a následně poskytuje detailní statistiky o obsahu, jako je počet slov různých typů nebo sumace číselných hodnot v textu.

✨ Funkcionality
Přihlašovací systém: Přístup pouze pro registrované uživatele.

Komplexní analýza: Počítá slova s velkým počátečním písmenem, velká/malá písmena a identifikuje čísla.

Grafické znázornění: Vytváří textový sloupcový graf četnosti délek slov.

Čistý kód: Využívá vestavěné metody Pythonu pro efektivní zpracování řetězců.

💡 Tip pro sekci "About" na GitHubu:
Python-based text analysis tool with user authentication and statistical visualization. Focuses on string manipulation and data processing without external dependencies.

🐍 Příklad komentovaného kódu (v angličtině):
V části, kde čistíš slova od interpunkce, by kód mohl vypadat takto:

Python

# Create a clean list of words by stripping punctuation
cleaned_words = []
for word in raw_text.split():
    # Remove dots and commas from the edges of words
    clean_word = word.strip(".,:;")
    if clean_word:
        cleaned_words.append(clean_word)

# Count the frequency of word lengths
word_lengths = {}
for word in cleaned_words:
    length = len(word)
    # Increment length count in a dictionary
    word_lengths[length] = word_lengths.get(length, 0) + 1
👤 Autor / Author: Adam Seifert

Kontakt: seifert.promotion@gmail.com

Projekt vznikl v rámci kurzu Datový Analytik s Pythonem od Engeto.
