# CS 203 Lesson 4 Activity
Name: Joreese Clyde Manginsay

## Step 2: Debugger
- Values of total and n at each pause:
  - Pause 1: total = 0, n = 4
  - Pause 2: total = 4, n = 8
  - Pause 3: total = 12, n = 15
  (The pause comes before `total += n` runs, so total is the sum of the earlier numbers only.)
- Final printed result: 27

## Step 3: Linter
- Rule codes and messages Ruff showed:
  - F401: `os` imported but unused
  - F841: Local variable `unused` is assigned to but never used
- What --fix fixed, and what you fixed yourself:
  - --fix removed the unused `import os` (a safe fix).
  - F841 remained because removing a variable can change behavior, so Ruff treats it as an unsafe fix. I deleted the line `unused = 10` myself, then Ruff reported no errors.
- What ruff format changed:
  - Added spaces around operators (`pi=3.14159` became `pi = 3.14159`, `pi*r*r` became `pi * r * r`).
  - Removed the extra spaces inside the call (`area( 2 )` became `area(2)`).
  - Added two blank lines between the function and the `print` line.

## Step 4: Packages
- What is in package.json:
  - name, version, description, main, scripts, keywords, author, license.
  - After installing ESLint it also has a `devDependencies` section: `"eslint": "^10.16.0"`. The `^` means any compatible newer version is allowed.
- What is in package-lock.json:
  - It is about 980 lines long, compared with about 15 lines for package.json. It records the exact version of ESLint and of every package it depends on.
- Why node_modules has so many folders:
  - ESLint depends on other packages, and those depend on others. npm installs the whole dependency tree, about 64 folders for the one package I asked for.

## Questions for class
- none