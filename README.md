First time:
1. Create a new repo in GitHub
2. Initializa your local folder as a git repository
git init
3. Add your files and commit
git add .
git commit -m "Initial commit"
4. connect local folder to GitHub
git remote add origin https://github.com/NitinGupta1968/ai-training.git
5. Push your code to GitHub
git push -u origin master
6. Check git repo status
git status

Ongoing:
7. Add your files and commit
git add .
git commit -m "Initial commit"
git push 
git status

8. pip related
If pip command does not work:
try > python -m pip freeze

upgrade pip first
python -m pip install --upgrade pip

pip freeze > requirements.txt
pip install -r requirements.txt

