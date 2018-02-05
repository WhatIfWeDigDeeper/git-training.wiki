[Guiding principles and implications](https://git-scm.com/book/en/v2/Getting-Started-A-Short-History-of-Git)
* Speed
  * _everything is local_
* Simple design
* Strong support for non-linear development (thousands of parallel branches)
  * _painless branching_
* Fully distributed
  * _full history cloned locally_
* Able to handle large projects like the Linux kernel efficiently (speed and data size)
  * snapshots & pointers

Persistent map of keys and values.  Pointers to trees and blobs.
    
    echo “Apple II” | git hash-object —-stdin

    open .git
    # print out content of file
    git cat-file sha1 -p

like a high-level versioned, file system that sits on top of your file system.
Linus Torvalds OS engineer.

like 3 mini file systems

    #ls
    git branch

    #cd
    git checkout

    #mkdir
    git checkout -b



