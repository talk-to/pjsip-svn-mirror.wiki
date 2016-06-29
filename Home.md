To clone
--------

Use git-svn

    git svn clone -T trunk -t tags -b branches/projects --prefix=svn/ http://svn.pjsip.org/repos/pjproject

To update
---------

In branch trunk,

    git svn fetch
    git merge svn/trunk
    ./create-branches.sh

Push the updates

    git push origin --all

create-branches.sh
------------------

```sh
#!/bin/bash

for b in $(git for-each-ref refs/remotes/svn/ --format='%(refname:short)' | grep -v '@' | sed 's/svn\///')
do
    echo "Updating branch: $b"
    git branch -f $b svn/$b;
done
```