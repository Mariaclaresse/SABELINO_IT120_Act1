git init
git add .
git commit -m "Initial commit with base files"
git branch -M main
git checkout -b SABELINO_B1
git add Profile.txt
git commit -m "Add birth place, religion, parents info to Profile.txt"
git checkout main
git checkout -b SABELINO_B2
git add Education.txt
git commit -m "Add Collge, Program, Year Level to Education.txt"
git checkout main
git checkout -b SABELINO_B3
git add Background.txt
git rm -f Test.py
git commit -m "Update Background.txt and remove Test.py"
git checkout main
git checkout -b SABELINO_B4
git add Readme.txt
git rm -f Test.py
git commit -m "Add Readme commands and remove Test.py"
git remote add origin https://github.com//Mariaclaresse/SABELINO_IT120_Act1.git
git git push -u origin main
git push origin SABELINO_B1 SABELINO_B2 SABELINO_B3 SABELINO_B4
