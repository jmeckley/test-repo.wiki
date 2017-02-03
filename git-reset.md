if the repo is remote use 
````
git push mathnet +[SHA]^:master
````
if the repo is local you can use
````
git reset HEAD^ --hard
git push mathnet -f
````
------------------------
use this if you want to remove the latest commit from history. Where `[SHA]` is the hash of the latest commit
`^` points to the parent commit and `+` fast forwards to that commit