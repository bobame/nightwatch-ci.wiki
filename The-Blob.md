# 1. Git Stuff

```
# Delete remote branch
git checkout upstream/master
git branch --delete <local_branch_name>
git push origin --delete <remote_branch_name>


# Steps after PR Merge
git checkout upstream/master
git fetch --all --prune # fetches ALL branches from repo
git checkout -b <new_branch_name>

# Stash
git stash show -p

# Setup new fork from clone upstrea
1. Browser -> click fork button on repo
2. Browser -> copy clone command for fork (git clone repo.git)
3. CLI -> run the copied clone command (origin gets added by default)
4. CLI -> git remote add upstream repo/upstream

# Output of git remote -v
origin  git@<website>:<user>/<project_name>.git (fetch)
origin  git@<website>:<user>/<project_name>.git (push)
upstream        git@<website>:<upstream>/<project_name>.git (fetch)
upstream        git@<website>:<upstream>/<project_name>.git (push)
```

### When you have 2 aged PRs, 1 checked out from the other
```
1. Squash, merge, delete branch of 1st one
   1b. Delete locally too, `git branch -D <1st_branch_name>`
2. Refresh or nav to 2nd one, you will see new conflicts
3. Git checkout 2nd one
4. Do fetch `git fetch --all --prune`
5. Do rebase `git rebase -i upstream/master`
   5b. After rebase, verify commits from 1st PR there `git lg -n <NUM>` (see below)
6. Delete commits in 1st branch PR
7. Confirm/complete rebase
   7b. RARE - Fix merge conflicts
8. Git push hard changes, `git push origin HEAD -f`
9. Refresh PR on 2nd one, wait for whatever pre-merge check to complete
10. Squash, merge, delete 2nd branch

Note on git lg:
git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"
```

----

# 2. Bash Stuff

Jenkins broken down anybody?
Awesomeness on :two_hearts: [Codeacademy](https://www.codecademy.com/paths/web-development/tracks/learn-the-command-line)

```
#!/bin/bash

# 1. Greet user
echo "Greetings dear user"

# 3. Store version
firstline=$(head -n 1 source/changelog.md)

# 4. Save version part
read -a splitfirstline <<< $firstline
version=${splitfirstline[1]}

# Get user response to continue
echo 'Do you want to continue? (enter "1" for yes, "0" for no)'
read versioncontinue

# Perform action based on response
if [ $versioncontinue -eq 1 ]
then
  echo "OK"
  for filename in source/*
    do
      if [ "$filename" == "source/secretinfo.md" ]
      then
        echo "Not copyintg" $filename
      else
        echo "Copying" $filename
        cp $filename build/.
      fi
    done
else
  echo "Please come back when you are ready"
fi

# Display result
cd build/
echo ""
echo "INFO:\tBuild version $version contains:"
ls

# Print for testing
echo ""
echo "------ Reference -------"
echo "firstline" $firstline
echo "version" $version
echo "versioncontinue" $versioncontinue
```


----

# 3 Shell Stuff

```
alias p=pwd
alias ll='ls -l'
alias lla='ls -ltra'
alias llr='ls -lr | head -5 '
alias c='clear'
alias h='history'
alias cc="for i in {0..100}; do printf '\n'; done"
alias cb='cat ~/.bash_profile '
alias sb='source ~/.bash_profile '

alias runt='FYI_ENVIRONMENT="staging" FYI_HOST="http://fyi-staging.some.company.com"  npm run package_npm_script_name  '

alias gd='git diff '
alias gs='git status '
alias ga='git add '
alias gaa='git add -A '
alias gau='git add -u '
alias gc='git commit -m '
alias gtest='git add -A; git commit -m "just testing" '
alias gtestp='git add -A; git commit -m "just testing" ; git push origin HEAD '
alias gf='git fetch --all --prune '
alias gr='git rebase -i upstream/master '
alias gph='git push origin HEAD '
alias gl='git lg -n '
alias grs='git restore '
alias gb='git branch -v '
alias gcan='git commit --amend --no-edit '

alias dai='cd /Users/grace/Documents/zdailies; ls -lr | head -5 '
alias gogit='cd /Users/grace/git; ls -ltr '
alias golearn='cd /Users/grace/Documents/zlearn; ls -ltr '
alias chromev='/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --version'

alias python=python3

alias ob='vi ~/.bash_profile '

git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"


export PATH="/usr/local/Caskroom/chromedriver:$PATH"

[[ -r "/usr/local/etc/profile.d/bash_completion.sh" ]] && . "/usr/local/etc/profile.d/bash_completion.sh"

setopt interactivecomments

export JENKINS_TOKEN='<long_token_here>'
export JENKINS_USERNAME='<username>'

export NODE_EXTRA_CA_CERTS=$HOME/.config/some-corp-ca-certs.pem
security find-certificate -a -p -c "Some Corporate Root" > $NODE_EXTRA_CA_CERTS
```

----

# 4 Selectors Stuff

```
div[class]:not([style])>button
CONTEXT -> used dialog button where css is preferred
- footer.bp3-dialog-footer button:not([class*=success])
+ footer.bp3-dialog-footer button[class*=success]
```
[Stackoverflow](https://stackoverflow.com/questions/53927485/how-to-write-a-css-selector-selecting-elements-not-having-a-certain-attribute)


----

# 5 Cypress Stuff

* Click checkbox children of table
```
const tableBody = "div.rt-tbody";
const rowCheckboxes = "div.rt-tr-group label.bp3-checkbox";

cy.get(tableBody).find(rowCheckboxes).then(val => {
  console.log(typeof val, val); // Object, jQuery.fn.init(38)
  console.log(val.length);      // ex. 38
});
```

* Click last N checkboxes
```
const tableBody = "div.rt-tbody";
const rowCheckboxes = "div.rt-tr-group label.bp3-checkbox"; <--- ref back

cy.get(tableBody).find(rowCheckboxes).then(val => {
  const startIdx = val.length - count;
  for(let i=startIdx; i<val.length; i++) {
    cy.get(rowCheckboxes).eq(i).click(); <-- cannot click() on element detached from dom
  }
});
```

* Perform action only if element visible, this is in page file, called from spec file
```
/** PAGE */
export function areRowsAvailable() {
  // Author does NOT recomment this approach, but gives as workaround
  // https://github.com/cypress-io/cypress/issues/395#issuecomment-275499926
  cy.wait(5000);
  return new Promise((resolve, reject) => {
    cy.get("body").then((body) => {
      if (body.find(pivots.noRowsFoundMssg.length)) {
        resolve();
      } else {
        reject("INFO: No rows available");
      }
    });
  });
}

/** SPEC */
it("16. [Feature] Title", function functionName() {

    // Proceed workflow if rows available
    pageName
      .areRowsAvailable()
      .then(() => {
        doStuff();
        doOtherStuff();
      })
      .catch((e) => { console.log(e) });
  });
```

----

# 6. SSH Stuff

[reference](https://linuxize.com/post/how-to-use-scp-command-to-securely-transfer-files/)
scp remote_username@10.10.0.2:/remote/file.txt /local/directory

[reference-zip dir](https://coolestguidesontheplanet.com/how-to-compress-and-uncompress-files-and-folders-in-os-x-lion-10-7-using-terminal/)
zip -r archive_name.zip folder_to_compress

----

# 7. Random Bits

one/two liner version? (ex. getting all countries in dropdown, minus the flag)
```
let arr = []
for (const a of document.querySelectorAll("option[label]")) {
  country = a.textContent.replace(/[\W_]+/g,"");
  arr.push(country);
}
console.log(arr)
```
ref [grab content](https://stackoverflow.com/a/42907920), [remove flags](https://stackoverflow.com/questions/20864893/replace-all-non-alpha-numeric-characters-new-lines-and-multiple-white-space-wi)

```
# todoIds
let arr = [];
for (const a of document.querySelectorAll("tr[class*=Row] td[class*=Cell]:first-of-type"))
{
  const todoId = a.textContent;
  arr.push(todoId);
}
JSON.stringify(arr).replace(/['"]+/g, '')
```

----

```
Shortcuts:
OPT + SHIFT + K for 
CMD + SHIFT + B on safari to show bookmarks
CMD + D to add bookmark on safari
CMD + R to open containing dir from spotlight search

Ssh issue - 
$ ssh-keygen -t rsa -b 4096 -C “gnellore@email.com”
	1. -C is a comment
 	2. Always choose the default file location path: ~/.ssh/id_rsa
	3. Never have an empty pass phrase

$ cat /Users/grace/.ssh/id_rsa.pub.  # always copy in the pub!! The public key  

$ ssh-add # add credentials to your terminal session, has to be done every reboot

# lookup ssh-add cancel command

Terminal - 
history 0 | tail -25 | nl
find . -iname requirements.sh. #./fusionx-apps-automation/requirements.sh
	1. “.” is from current path and default searches subfolders
	2. -iname searches filename case insensitive
	3. For current level, need to do find . -maxdepth 1 -iname <filename>
	4. Use -mindepth 3 -maxdepth 5 , before -iname / -name
	5. -name/-iname for regex matching, ind . -iname “starting*"
	6. find . -type d -iname “requi*" , -type d (dir), f (file), s (soft links)
Tree -L 2 for maxdepth search 


Git Stuff

git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' —abbrev-commit"
git lg -n5
git branch -v # lists branches
git checkout -b gnellore/build408 # creates branch from current point
git diff —name-only 
fit fetch —all —prune # fetches all branches from remote to local
Git checkout master ; git pull ; # this one updates master to current changes in remote/upstream
Git checkout <mybranch>; git rebase -i master ; updates your current branch
Git branch —delete <name>
git restore

New Branch
Git pull
checkout -b test upstream/master


Venv
Create - python -m venv <name_of_venv>
Install 
First activate before installing, otherwise installs to the system
pip install <package_name>
pip show <package_name> # to see version num and location
Activate
source <venv_location>/bin/activate
check for prefix in terminal
Deactivate - deactivate


Jupyter
jupyter notebook
If token required, copy from terminal session 
pip install -i https://pypi.apple.com/simple 

document.querySelectorAll(“a[href*='/spec']");
```

CSS goodness
https://www.pineboat.in/post/css-selectors-selenium-webdriver-find-element-xpath-replaced/


----

8. Test Stuff from CodeAcademy

# /** ( Goods from [CodeAcademy](https://www.codecademy.com/paths/web-development/tracks/test-driven-development-javascript/modules/learn-mocha-tdd/lessons/tdd-with-mocha/exercises/review) )

LEARN TDD WITH MOCHA
Review
We have just covered Test Driven Development with Mocha.

At a high-level the process is:

1. **Write The Test** — Start with a test describing the functionality we’d like to see.
2. **Fail The Test** — Write code in response to the test that fails.
3. **Pass The Test** — The tests fail and communicate feedback to developers through error messages. 
It’s our responsibility to read those messages, then respond by writing the minimum amount of code to address those messages.
4. **Refactor Your Code** — See below.

----

The development process is guided by the red-green-refactor cycle.

Red
Write a test that covers the functionality you would like to see implemented. 
You don’t have to know what your code looks like at this point, you just have to know what it will do.

Run the test. You should see it fail. 
Most test runners will output red for failure and green for success. 
While we say “failure” do not take this negatively. It’s a good sign! 
By seeing the test fail first, we know that once we make it pass, our code works.

Green
Read the error message from the failing test, and write 
as little code as possible to fix the current error message. 
By only writing enough code to see our test pass, 
we tend to write less code as a whole. 
Continue this process until the test passes.

This may involve writing intermediary features covering lower level 
functionality which require their own Red, Green, Refactor cycle. 
The edge-case was an example of this.

Do not focus on code quality at this point. 
Be shameless! We simply want to get our new test passing.

Refactor
Clean up your code, reducing any duplication you may have introduced. 
This includes your code as well as your tests.

Treat your test suite with as much respect as you would your live code, 
as it can quickly become difficult to maintain if not handled with care. 
You should feel confident enough in the tests you’ve written 
that you can make your changes without breaking anything.

# */

#### LinkedIn Goods
[node-js-testing-and-code-quality](https://www.linkedin.com/learning/node-js-testing-and-code-quality)
[dynamic-websites-with-node-and-express](https://www.linkedin.com/learning/building-a-website-with-node-js-and-express-js-3/dynamic-websites-with-node-and-express)
[node with alex banks](https://www.linkedin.com/learning/search?keywords=node%20js%20alex%20banks)


