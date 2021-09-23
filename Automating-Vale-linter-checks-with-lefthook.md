* Install [lefthook](https://github.com/evilmartians/lefthook/blob/master/docs/full_guide.md)

    I used `yarn add -D @arkweid/lefthook`

  * Install [yarn](https://www.liquidweb.com/kb/how-to-install-yarn-on-windows/) if necessary: `choco install yarn` 

    **Note:** This method installs all necessary files besides just yarn.
* For first time users initialize lefthook with the following command: `lefthook install`
* Register your hook (You can choose any hook from this [list](https://git-scm.com/docs/githooks)), for example, pre-push githook:

  `lefthook add pre-push`
* Create `lefthook.yml` file
<pre><code># EXAMPLE USAGE
# For explanation refer to following link:
# https://github.com/evilmartians/lefthook/blob/master/docs/full_guide.md

pre-push:
  parallel: true
  commands:
    vale:  # Requires Vale: https://docs.errata.ai/vale/install
      tags: documentation style
      files: git diff --name-only 2.2.1 origin/2.2.1
      # file type used for glob can be changed to *.md or other types of files
      glob: '*.dita'
      run: vale --config .vale.ini {files}
</pre></code>

   **Note:** When changing branches then this line in the lefthook.yml file has to be changed: `files: git diff --name-only <local repo> <remote repo>`
    
   For example, from `files: git diff --name-only 2.2.1 origin/2.2.1` to `files: git diff --name-only master origin/master`
   
   **Note:** Link to full [lefthook guide](https://github.com/evilmartians/lefthook/blob/master/docs/full_guide.md)

* Copy necessary Vale files to your repo

  * .vale.ini
  * styles 

* Add below files/folders to your .gitignore file

  * lefthook.yml
  * package.json
  * yarn.lock
  * .vale.ini
  * styles/
  * node_modules/

* Run lefthook locally: `lefthook run pre-push`

* Enter `git push` to push commit to remote repo.

**Unsuccessful git push**

![Unsuccessful git push](https://github.hpe.com/eric-szegedi/vale_linter/blob/master/images/unsuccessful_git_push.png)

**Successful git push**

![Successful git push](https://github.hpe.com/eric-szegedi/vale_linter/blob/master/images/successful_git_push.png)

