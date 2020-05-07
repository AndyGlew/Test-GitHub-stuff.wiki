Q: can I use subdirectories in a GitHub wiki? 

A: yes, but... problems

BOTTOM LINE: 
* maybe nice to organize files when you got clone
* but risky - easy to lose stuff
* probably not worth doing


A: it looks like I can, but...
* [[file-in-subdir]] --links-to--> subdir/file-in-subdir
* links with a subdir relative part fail
   * [[subdir/file-in-subdir]]
   * [[subdir/new-file-in-subdir]]
i.e. it almost looks like the GitHub wiki walks the whole tree, as if with `find`

Q: what happens when the same filename is in both parent and child directories?  Does one win?
* A: it seems
   1. the wiki walks the tree
   2. but then munges the filename, eliminating the subdir path
   * resulting in two links in the sidebar
       * sidebar
            * Pages 4
            * Home
            * file in subdir
            * same filename in parent and child dir
            * same filename in parent and child dir
       * - but they both map to the same file, that in the parent
       * i.e. the subdir file is lost, inaccessible, if same filename occurs in parent

* same-filename-in-parent-and-child-dir.md
* [[same-filename-in-parent-and-child-dir]]


Q: can I use subdir/ in other link formats, not \[[link]]?
