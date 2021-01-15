Following direction from [Git](https://git-scm.com/book/en/v2/Git-and-Other-Systems-Migrating-to-Git):

```
svn co https://svn.aer.com/svn/aer/project/RD/MONORTM/
cd monortm
svn log -q | awk -F '|' '/^r/ {sub("^ ", "", $2); sub(" $", "", $2); print $2" = "$2" <"$2">"}' | sort -u > authors-monortm.txt
echo "(no author) = no_author <no_author@no_author>" >> authors-monortm.txt
mv authors-monortm.txt ..

cd ..
git svn clone https://svn.aer.com/svn/aer/project/RD/MONORTM/ --authors-file=authors-monortm.txt --no-metadata --prefix "" -s monortm_git
cd monortm_git
for t in $(git for-each-ref --format='%(refname:short)' refs/remotes/tags); do git tag ${t/tags\//} $t && git branch -D -r $t; done
for b in $(git for-each-ref --format='%(refname:short)' refs/remotes); do git branch $b refs/remotes/$b && git branch -D -r $b; done
for p in $(git for-each-ref --format='%(refname:short)' | grep @); do git branch -D $p; done
git branch -d trunk
git remote add origin git@github.com:AER-RC/monoRTM.git
git push origin --all
git push origin --tags
```
