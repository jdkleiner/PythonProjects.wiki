```
# see jobs running 
jobs

# The fg command switches a job running in the background into the foreground
fg nano HYDR.py

# change permissions on all files in a directory (Required for HSP2 work):
jkleiner@deq3:/opt/model/HSPsquared$ sudo chgrp modelers HSP2/* -R
jkleiner@deq3:/opt/model/HSPsquared$ sudo chmod g+w HSP2/* -R

# change file owner and group information
chown

# Search shell command history
history | grep "STRING_TO_SEARCH_HERE'
```

Fixing git permissions on deq1:
```
Also, here is the command to make sure that we both can do stuff in there once you are back in sudo: 
sudo chgrp modelers .git
sudo chgrp modelers .git/* -R
sudo chmod g+w .git/* -R
```