Before cloning this repository, make sure you have installed [LFS](https://git-lfs.github.com/), which is a Git extension for large file storage:

```shell
$ brew install git-lfs
$ git lfs install
```

This will avoid downloading large files from this repository, which may take forever and easily fail the cloning process. 

In the root directory, ```.gitattributes``` ignores specified large files:

```
*.npz filter=lfs diff=lfs merge=lfs -text
*.h5 filter=lfs diff=lfs merge=lfs -text
*.tif filter=lfs diff=lfs merge=lfs -text
*.npy filter=lfs diff=lfs merge=lfs -text
```