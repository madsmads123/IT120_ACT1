# Create a new directory
mkdir Maruhom_IT120_act1

# Move into the newly created directory
cd Maruhom_IT120_act1

# Create multiple text and Python files
touch Profile.txt
touch Education.txt
touch Background.txt
touch Readme.txt
touch Test.py

# Initialize a new Git repository
git init

# Check Git status
git status

# Stage all files
git add .

# Check status again
git status

# Commit the staged files
git commit -m "Added files"

# Create new branches
git branch Maruhom_B1
git branch Maruhom_B2
git branch Maruhom_B3
git branch Maruhom_B4

# List all branches
git branch

# Switch to branch Maruhom_B1
git checkout Maruhom_B1

# Check status (Profile.txt was modified)
git status

# Stage Profile.txt
git add Profile.txt

# Check status again
git status

# Commit the change
git commit -m "Added files"

# Attempted to checkout a non-existent branch (Maruhom)
git checkout Maruhom    # Error here

# Checkout the correct branch again (still on Maruhom_B1)
git checkout Maruhom_B1

# Switch to branch Maruhom_B2
git checkout Maruhom_B2

# Check status (Education.txt was modified)
git status

# Stage Education.txt
git add Education.txt

# Check status again
git status

# Commit the change
git commit -m "Added files"

# Switch to branch Maruhom_B3
git checkout Maruhom_B3

# Check status (Background.txt was modified)
git status

# Stage Background.txt
git add Background.txt

# Check status again
git status

# Commit the change
git commit -m "Added files"

# Remove Test.py from the repository (staging it for deletion)
git rm Test.py

# Check status (Test.py staged for deletion)
git status

# Commit the deletion (with a corrected message)
git commit -m "Remove Test.py"

# Switch to branch Maruhom_B4
git checkout Maruhom_B4