Welcome to the Asistencia_19Feb_PM wiki!

C:\Users\a01284611\Desktop\Asistencia_19Feb_PM>git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

C:\Users\a01284611\Desktop\Asistencia_19Feb_PM>git branch LissetHdz

C:\Users\a01284611\Desktop\Asistencia_19Feb_PM>git log --all --graph
* commit 43ba4a08a43d401f6e71867c031e8817b7ef0836 (HEAD -> main, origin/main, origin/HEAD, LissetHdz)
  Author: DUMEER <dumeer00@gmail.com>
  Date:   Mon Feb 19 19:37:19 2024 -0600

      Crea archivo para pase de asistencia

C:\Users\a01284611\Desktop\Asistencia_19Feb_PM>git checkout LissetHdz
Switched to branch 'LissetHdz'

C:\Users\a01284611\Desktop\Asistencia_19Feb_PM>git add asistencia.txt

C:\Users\a01284611\Desktop\Asistencia_19Feb_PM>git commit -m 'Asistencia Lisset'
error: pathspec 'Lisset'' did not match any file(s) known to git

C:\Users\a01284611\Desktop\Asistencia_19Feb_PM>git status
On branch LissetHdz
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   asistencia.txt


C:\Users\a01284611\Desktop\Asistencia_19Feb_PM>git add asistencia.txt

C:\Users\a01284611\Desktop\Asistencia_19Feb_PM>git commit -m 'Commit Lis'
error: pathspec 'Lis'' did not match any file(s) known to git

C:\Users\a01284611\Desktop\Asistencia_19Feb_PM>git commit -m 'Commit asis'
error: pathspec 'asis'' did not match any file(s) known to git

C:\Users\a01284611\Desktop\Asistencia_19Feb_PM>git commit -m 'jddof'
[LissetHdz df17d3d] 'jddof'
 Committer: Lisset Hernández Montoya <A01284611@tec.mx>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly:

    git config --global user.name "Your Name"
    git config --global user.email you@example.com

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 1 file changed, 1 insertion(+), 1 deletion(-)

C:\Users\a01284611\Desktop\Asistencia_19Feb_PM>git log --all --graph
* commit df17d3dcd694562e194cd23392d6054fd2661abe (HEAD -> LissetHdz)
| Author: Lisset Hernández Montoya <A01284611@tec.mx>
| Date:   Mon Feb 19 19:48:09 2024 -0600
|
|     'jddof'
|
* commit 43ba4a08a43d401f6e71867c031e8817b7ef0836 (origin/main, origin/HEAD, main)
  Author: DUMEER <dumeer00@gmail.com>
  Date:   Mon Feb 19 19:37:19 2024 -0600

      Crea archivo para pase de asistencia

C:\Users\a01284611\Desktop\Asistencia_19Feb_PM>git checkout main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

C:\Users\a01284611\Desktop\Asistencia_19Feb_PM>git push origin LissetHdz
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 6 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 328 bytes | 328.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
remote:
remote: Create a pull request for 'LissetHdz' on GitHub by visiting:
remote:      https://github.com/LissetHdz/Asistencia_19Feb_PM/pull/new/LissetHdz
remote:
To https://github.com/LissetHdz/Asistencia_19Feb_PM.git
 * [new branch]      LissetHdz -> LissetHdz