# zadanie 1

Po usunięciu 
```
0.238 
0.255    /site/index.html
0.256       L14 |        Breach Checker</h1>
0.256                                  ^ Tag must be paired, no start tag: [ </h1> ] (tag-pair)
0.256 
0.258 Scanned 1 files, found 1 errors in 1 files (22 ms)
```
Po przywróceniu
https://github.com/HeavePL/breach-checker/actions/runs/48793860879/job/150013716626


# zadanie 2

nieudane uruchomienie: https://github.com/HeavePL/breach-checker/actions/runs/48796166106

udane uruchomienie: https://github.com/HeavePL/breach-checker/actions/runs/48796205916

# zadanie 3
```
docker pull ghcr.io/heavepl/breach-checker-backend:latest
latest: Pulling from heavepl/breach-checker-backend
Digest: sha256:74438d401e21181eeb38d94642a1df1e589073dad9dc4ce6240c5587c82c4ca5
Status: Image is up to date for ghcr.io/heavepl/breach-checker-backend:latest
ghcr.io/heavepl/breach-checker-backend:latest
```

```
docker pull ghcr.io/heavepl/breach-checker-backend:4ada5914ed4811cc8631c080a65c5e5d2ffb48bc
4ada5914ed4811cc8631c080a65c5e5d2ffb48bc: Pulling from heavepl/breach-checker-backend
Digest: sha256:b9315cb5cce24df7d7d7fce164fce64ae1ee1a315913628326ec7c8b8ca9be19
Status: Image is up to date for ghcr.io/heavepl/breach-checker-backend:4ada5914ed4811cc8631c080a65c5e5d2ffb48bc
ghcr.io/heavepl/breach-checker-backend:4ada5914ed4811cc8631c080a65c5e5d2ffb48bc
```

```
docker images --digests ghcr.io/heavepl/breach-checker-backend
REPOSITORY                               TAG                                        DIGEST                                                                    IMAGE ID       CREATED          SIZE
ghcr.io/heavepl/breach-checker-backend   4ada5914ed4811cc8631c080a65c5e5d2ffb48bc   sha256:b9315cb5cce24df7d7d7fce164fce64ae1ee1a315913628326ec7c8b8ca9be19   b9315cb5cce2   15 minutes ago   211MB
ghcr.io/heavepl/breach-checker-backend   latest                                     sha256:74438d401e21181eeb38d94642a1df1e589073dad9dc4ce6240c5587c82c4ca5   74438d401e21   15 minutes ago   211MB
ghcr.io/heavepl/breach-checker-backend   1.0.0                                      sha256:24c71e34d4c19327275ae482c02625e4f75345f63f2cdc8eb4a80b6a6eb9e3cc   24c71e34d4c1   7 days ago       211MB
```

```
docker push ghcr.io/heavepl/breach-checker-backend:latest
The push refers to repository [ghcr.io/heavepl/breach-checker-backend]
e3e428093f5e: Layer already exists
286d8c291daa: Layer already exists
40748add9f4f: Layer already exists
30cf67d7101c: Layer already exists
ec3bef6f3b5a: Layer already exists
aa41879f5bd3: Layer already exists
7973a6a49612: Layer already exists
acd1f33e377a: Layer already exists
b49a6d8eeebe: Layer already exists
error from registry: unauthenticated: User cannot be authenticated with the token provided.
```