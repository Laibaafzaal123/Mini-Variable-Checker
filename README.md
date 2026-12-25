# Mini Variable Checker

A beginner-friendly Mini Compiler Construction project built with Flask, HTML, CSS, JavaScript and Supabase PostgreSQL.

## Compiler flow (7 phases)

`Source Code → Lexer → Parser → AST → Semantic Analysis → Intermediate Code → Optimization → Interpreter`

The requested classroom overview is visible as: **Code → Lexer → Parser → AST → Semantic Check / Interpreter**. The interface also shows all seven implementation phases.

1. **Lexer** – converts source text into tokens.
2. **Parser** – checks grammar and builds the program structure.
3. **AST** – displays the Abstract Syntax Tree.
4. **Semantic Analysis** – checks declarations and data types.
5. **Intermediate Code** – generates three-address-style instructions.
6. **Optimization** – performs safe constant folding.
7. **Interpreter** – executes valid programs and displays output.

## Supported MiniVC syntax

```text
int age = 20;
float price = 10.5;
string name = "Laiba";
bool active = true;
age = age + 1;
print(age);
print(price);
```

Supported types: `int`, `float`, `string`, `bool`. Operators: `+ - * / == != < > <= >=`. Use semicolons. Expressions support parentheses and unary minus.

## Run on Windows

Open PowerShell in this project folder:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
python app.py
```

Open http://127.0.0.1:5000 in your browser.

If PowerShell blocks activation, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` in that same terminal, then activate again.

## Supabase setup

1. Open your Supabase project.
2. Go to **SQL Editor** and run the contents of `schema.sql`.
3. Copy `.env.example` to `.env`.
4. Set `SUPABASE_URL` and `SUPABASE_KEY` in `.env` using your project's API URL and publishable/anon key.
5. Restart Flask.

The app still runs its compiler locally if Supabase is not configured. The database status appears in the interface. Configure suitable Supabase Row Level Security policies for your own project before using it beyond a local class demo. Never expose a service-role key.

## Demo test cases

**Valid**
```text
int age = 20;
float price = 10.5;
int total = 5 + 3 * 2;
print(age);
print(total);
```

**Undeclared variable**
```text
age = 20;
```

**Type mismatch**
```text
int score = "high";
```

**Syntax error**
```text
int age = 20
```

## Project structure

- `app.py` – Flask routes and API
- `compiler/` – lexer, parser, semantic checker, intermediate code, optimizer and interpreter
- `templates/index.html` – web interface
- `static/style.css` – responsive UI
- `static/app.js` – frontend interaction and result rendering
- `database/repository.py` – Supabase integration
- `schema.sql` – database table
- `.env.example` – safe environment template
