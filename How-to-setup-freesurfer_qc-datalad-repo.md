This is more or less following the instructions here:
http://handbook.datalad.org/en/latest/basics/101-139-gin.html

1. Deface and copy freesurfer files with:  
   `midla/notebooks/run_deface_on_t1.mgz.ipynb`
2. Create a repo on gin, set it to private, don't initialize it with any contents.
3. run `datalad create -c text2git --force .` in the freesurfer_qc directory
4. save the files `datalad save -m "initial commit of freesurfer outputs"`
4. ssh-add your gin ssh key if you haven't already
5. run `datalad siblings add -d . --name gin --url git@gin.g-node.org:/shotgunosine/freesurfer_qc.git`, this took me about 10 minutes for ~26 GB.
6. upload all the data, this is slow: `datalad push --to gin --data anything -f all`, it took me an hour or two for ~26GB.