
Idat preprocessor function for use with Web applications.

This utility has also been dockerized and can be found in dockerhub [here](https://hub.docker.com/repository/docker/konlaz/r-minfi/general).


How to use:

```
bash

docker pull konlaz/r-minfi

docker run --rm -it -v ./[youridatfolder]:/workspace/idat -v ./out:/workspace/results konlaz/r-minfi
```
