# 1:
```

Bez ignore
breach-checker-frontend:prod (alpine 3.24.4)
============================================
Total: 13 (HIGH: 13, CRITICAL: 0)
Z ignore
breach-checker-frontend:prod (alpine 3.24.4)
============================================
Total: 13 (HIGH: 13, CRITICAL: 0)
```
```

bez ignore
breach-checker-backend:prod (debian 13.8)
=========================================
Total: 54 (HIGH: 54, CRITICAL: 0)

z ignore
breach-checker-backend:prod (debian 13.8)
=========================================
Total: 7 (HIGH: 7, CRITICAL: 0)
```

# 2:
```
backend-1  | FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']
```

```
C:\Users\Student_PL\Documents\mw_Cyb_4\breach-checker>docker compose exec backend touch /etc/test
touch: cannot touch '/etc/test': Read-only file system
What's next:
    Debug this Compose error with Gordon → docker ai "help me fix this compose error"
```
```
C:\Users\Student_PL\Documents\mw_Cyb_4\breach-checker>docker compose exec backend touch /tmp/test
```
```
C:\Users\Student_PL\Documents\mw_Cyb_4\breach-checker>docker compose exec backend grep CapEff /proc/1/status
CapEff: 0000000000000000
```

# 3:

```
docker history sekret-demo:plik
IMAGE          CREATED          CREATED BY                                      SIZE      COMMENT
<missing>      22 seconds ago   COPY klucz.txt /tmp/klucz.txt # buildkit        12.3kB    buildkit.dockerfile.v0
```

```
Get-ChildItem obraz/blobs/sha256 | Where-Object { tar -tf $_.FullName 2>$null | Select-String '^tmp/klucz.txt$' } | ForEach-Object { tar -xOf $_.FullName tmp/klucz.txt }
tajny-klucz-tomasz
```