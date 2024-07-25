## This is an overview of the server setup

- everyone has to install `anaconda` locally for themselves
- the docker containers are shared with all other users, therefore naming is very important --> user name in container name

### There are some special "artifacts" which have to be considered

- the `biopython` package can not be installed with poetry and pip one has to use `conda install biopython`
- When interested in running `mkdocs`:
   *  same goes for the `notebook` package, also needs `conda install notebook`