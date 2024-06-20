The purpose of this page is to compile a list of resources that provide options and alternatives to data storage for the 311 Data project.

### Storing Data Without Git Large File System (LFS) 
TLDR:
- without LFS, git stores the file and its history across all commits
- even after deleting the file from the repo, committed changes to these files can balloon the repo and make it tedious for developers


Full Top answer a Stack Overflow [What is the advantage of git LFS (Stack Overflow)](https://stackoverflow.com/questions/35575400/what-is-the-advantage-of-git-lfs)...

> One specificity of Git (and other distributed systems) compared to centralized systems is that each repository contains the whole history of the project. Suppose you create a 100 MB file, modify it 100 times in a way that doesn't compress well. You'll end up with a 10 GB repository. This means that each clone will download 10 GB of data, eat 10 GB of disk space on each machine on which you're making a clone. What's even more frustrating: you'd still have to download these 10 GB of data even if you git rm the big files.
>
> Putting big files in a separate system like git-lfs allow you to store only pointers to each version of the file in the repository, hence each clone will only download a tiny piece of data for each revision. The checkout will download only the version you are using, i.e. 100 MB in the example above. As a result, you would be using disk space on the server, but saving a lot of bandwidth and disk space on the client.
>
> In addition to this, the algorithm used by git gc (internally, git repack) does not always work well with big files. Recent versions of Git made progress in this area and it should work reasonably well, but using a big repository with big files in it may eventually get you in trouble (like not having enough RAM to repack your repository).

### Using Git LFS in the repo
- Enabling git LFS rewrites the project history (see [Git LFS FAQ](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-faq.adoc))
- Github limits organizations to a very small storage limit and bandwidth per organization, making the free tier difficult to work with
  - [Github docs for Git LFS Billing](https://docs.github.com/en/billing/managing-billing-for-git-large-file-storage/about-billing-for-git-large-file-storage)
  - [Github docs for Git LFS storage and bandwidth limits](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-storage-and-bandwidth-usage)
  - [About large file sizes and large repo sizes on Github](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)
