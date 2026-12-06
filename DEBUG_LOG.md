# DEBUG_LOG.md

# Session 5 — Individual Debugging Log

## My debugging entries

### Station 1 — Terminal and Git

#### 1. `git status` says "not a git repository"
- **What happened:** I moved one directory up with `cd ..` and then ran `git status`. Git displayed: `fatal: not a git repository (or any of the parent directories): .git`.
- **My guess:** I was no longer inside the `bughunt` repository.
- **How I checked:** I ran `pwd` to check my current directory.
- **The fix and whether it worked:** I returned to the repository directory with `cd bughunt` and ran `git status` again. It worked because I was back inside the repository.

#### 2. `cat tolmaa.txt` does not show the recipe
- **What happened:** I ran `cat tolmaa.txt`, but the file could not be found.
- **My guess:** I had typed the filename incorrectly.
- **How I checked:** I checked the filename in the repository. The correct name was `tolma.txt`.
- **The fix and whether it worked:** I ran `cat tolma.txt`. The recipe was displayed.

#### 3. Git commit does not include `lavash.txt`
- **What happened:** I created `lavash.txt` and then ran `git commit -m "Add lavash"`, but the file had not been added to the staging area.
- **My guess:** I had forgotten to stage the new file before committing.
- **How I checked:** I ran `git status` and saw that `lavash.txt` was untracked.
- **The fix and whether it worked:** I ran `git add lavash.txt`, followed by `git commit -m "Add lavash"`. The file was then included in the commit.

#### 4. `git switch dessert` does not work
- **What happened:** I tried to switch to a branch named `dessert`, but Git could not find that branch.
- **My guess:** The branch had not been created yet.
- **How I checked:** I ran `git branch` to see the available local branches.
- **The fix and whether it worked:** I ran `git switch -c dessert`. This created the branch and switched to it.

### Station 2 — Python Errors

#### 5. `NameError: name 'totl' is not defined`
- **What happened:** The program stopped on line 3 and displayed a `NameError`.
- **My guess:** The variable name was misspelled.
- **How I checked:** I compared the variable on line 3 with the variable defined on line 2. The correct name was `total`, not `totl`.
- **The fix and whether it worked:** I changed `totl` to `total` in the print statement. The variable name now matches the one defined earlier.

#### 6. The program prints `500500500` instead of `1500`
- **What happened:** The program printed `Total: 500500500`, although I expected `Total: 1500`.
- **My guess:** The value of `price` was a string, so Python repeated the text three times instead of multiplying a number.
- **How I checked:** I looked at the first line: `price = "500"`. The quotation marks show that the value is a string.
- **The fix and whether it worked:** I converted the value to an integer: `price = int("500")`. Then `price * 3` gives `1500`.

#### 7. `FileNotFoundError` for `recipe.txt`
- **What happened:** Python displayed `FileNotFoundError` because it could not find `recipe.txt`.
- **My guess:** The filename in the code did not match the actual filename.
- **How I checked:** I checked the folder contents. The folder contained `recipes.txt` and `read.py`.
- **The fix and whether it worked:** I changed the filename in the code to `recipes.txt`. It now matches the file in the folder.

#### 8. `IndexError: list index out of range`
- **What happened:** Python displayed an `IndexError` when the program tried to print `days[3]`.
- **My guess:** The program tried to access an item outside the list.
- **How I checked:** The list has three items. Python starts counting from 0, so the valid indexes are 0, 1, and 2.
- **The fix and whether it worked:** I changed `days[3]` to `days[2]`. This accesses the third item, `"Wed"`.

---

## Treasure Map — Answers

### 1. What does the program do?
The program reads a recipe, scales the ingredient amounts for a different number of people, saves the new recipe in an output file, and prints the name of that file.

### 2. Which file does it read?
It reads `tolma.txt`, as specified by `RECIPE_FILE = "tolma.txt"`.

### 3. Which file does it create?
It creates `tolma_for_6.txt`, as specified by `OUTPUT_FILE = "tolma_for_6.txt"`.

### 4. The original recipe is for how many people?
The original recipe is for 4 people. This is stated in the comment in the code.

### 5. What would you change to cook for 10 people?
I would change `PEOPLE = 6` to `PEOPLE = 10`. The program would calculate the scaling factor as `10 / 4 = 2.5` and multiply every ingredient amount by 2.5. I would also change the output filename to `tolma_for_10.txt`.

### 6. What happens if `tolma.txt` is missing?
Python raises a `FileNotFoundError` when the program tries to open `tolma.txt`. The program stops because it cannot read the recipe file.

---

## One real problem from my own coursework

### Accidentally deleting or changing code in VS Code
- **What happened:** While working on a programming assignment, I accidentally deleted part of a file in VS Code. When I tried to run the program, it did not work as expected.
- **My guess:** I thought I had accidentally removed an important part of the code.
- **How I checked:** I opened the file and compared the current code with the previous version using Git.
- **The fix and whether it worked:** I restored the missing code from the previous version using Git and ran the program again. It worked correctly.
