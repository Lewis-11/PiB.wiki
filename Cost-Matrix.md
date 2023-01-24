The CLI and website only accept cost matrices stored in plain text with the following format:

```
A,C,G,T
0,5,2,5
5,0,5,2
2,5,0,5
5,2,5,0
```

The format tries to omit unnecessary characters from the matrix. The matrix above is equivalent to the one displayed below (but please note this one is not compatible):

```
  A,C,G,T
A,0,5,2,5
C,5,0,5,2
G,2,5,0,5
T,5,2,5,0
```