To Create a Private Repository:
1. Go to the repositories section of your GitHub profile.
1. Click on the new button.	
2. Fill in the Repository name.
3. Click the private radio button.
4. Add a README file.
5. Click create repository.
6. From your repository, click on the green Code button and click on SSH
7. Copy the address using the copy icon.
8. Open Git Bash
9. Type git clone and then paste your copied SSH url
10. Enter a passphrase for your key
11. Type cd <<repository-name>>.
12. Type git status to see that the clone was successful
13. Edit the README.md file
14. When you are finished editing, type git add . into the command window
15. type git commit -m "<your message>"
16. type git push -u origin main
17. You will have to enter the passphrase again.
18. Check your GitHub to see that the commit was made on the remote private repository.