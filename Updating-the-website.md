There are numerous ways to make production (live) updates to the website. Here is the recommended (long) version:
1. Open GitHub Desktop, a text editor (like Sublime Text), and the command window (terminal)
2. In GitHub Desktop, clone the repository
3. In Sublime Text, open the repository folder
4. In the command window, start a local server and open local instance of website in any browser (like Chrome) (see the following page for further instructions as running a local server for this purpose will require Git, Ruby, and Bundler gems: https://github.community/t5/Support-Protips/Getting-started-with-GitHub-Pages-Part-3-Local-development-with/ba-p/2292)
5. Make changes in Sublime Text, save, and review in browser
6. When ready to push to production (or move into QA), review changed files in GitHub Desktop and then commit to gh-pages (or QA branch)