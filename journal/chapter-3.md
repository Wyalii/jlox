# Chapter 4: Scanning (Lexical Analysis)

Moving into the scanner phase of building an interpreter.
The scanner's job is to read raw source text and group characters into structured **tokens**.

---

## Core Concepts

- **Lexeme:** A raw slice or sequence of characters from
  the source code (for example, `var`, `123`, `==`, or `while`).

- **Lexical Analysis (Scanning):** Turning that stream of characters
  into meaningful chunks instead of treating the input as one giant string.

- **Token:** A class instance wrapping a lexeme with
  extra metadata—such as its token type, literal value, and
  line number—so later stages of the interpreter do not have to re-parse raw text.

- **Reserved Words & Operators:** Keywords like `if`, `while`, and
  `for`, plus operators and punctuation like `=`,
  `==`, and `!=`. Because they have fixed roles in the language, each gets its own `TokenType`.

---

## Mental Model: The "Lexigator"

<p align="center">
  <img src="images/lexigator.png" alt="LEXIGATOOOOR!">
</p>

> Think of the scanner as a **Lexigator**: a single loop
> that chomps through the input character by character and spits out tokens.

---

## Implementation Notes (Java)

- **`TokenType.java`:** An `enum` defining all valid token kinds (keywords, operators, literals, `EOF`, etc.).
- **`Token.java`:** A class holding token data (type, lexeme, literal, line).
- **`Scanner.java`:** Takes the source `String` and builds a `List<Token>`:
  - Runs a main scan loop over the source characters.
  - Uses helper methods for character movement and lookahead (such as advancing, peeking, and matching multi-character tokens like `==` or `!=`).
  - Uses a `switch` statement to handle single/multi-character tokens and reserved keywords.
