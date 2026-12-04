data skanu: 2026.12.03
wersja trivy: 0.76.0

PS C:\Users\Student_PL\Documents\mw_Cyb_4\breach-checker> docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/ aquasec/trivy:0.76.0 image --severity HIGH,CRITICAL breach-checker-frontend:przed

breach-checker-frontend:przed (alpine 3.24.4)
=============================================
Total: 13 (HIGH: 13, CRITICAL: 0)

PS C:\Users\Student_PL\Documents\mw_Cyb_4\breach-checker> docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/ aquasec/trivy:0.76.0 image --severity HIGH,CRITICAL breach-checker-frontend:prod

breach-checker-frontend:prod (alpine 3.24.4)
============================================
Total: 13 (HIGH: 13, CRITICAL: 0)

PS C:\Users\Student_PL\Documents\mw_Cyb_4\breach-checker> docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/ aquasec/trivy:0.76.0 image --severity HIGH,CRITICAL breach-checker-backend:dev

breach-checker-backend:dev (debian 13.8)
========================================
Total: 54 (HIGH: 54, CRITICAL: 0)

PS C:\Users\Student_PL\Documents\mw_Cyb_4\breach-checker> docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/ aquasec/trivy:0.76.0 image --severity HIGH,CRITICAL breach-checker-backend:prod

breach-checker-backend:prod (debian 13.8)
=========================================
Total: 54 (HIGH: 54, CRITICAL: 0)


PS C:\Users\Student_PL\Documents\mw_Cyb_4\breach-checker> docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/ aquasec/trivy:0.76.0 image --severity HIGH,CRITICAL --ignore-unfixed breach-checker-frontend:przed

breach-checker-frontend:przed (alpine 3.24.4)
=============================================
Total: 13 (HIGH: 13, CRITICAL: 0)

PS C:\Users\Student_PL\Documents\mw_Cyb_4\breach-checker> docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/ aquasec/trivy:0.76.0 image --severity HIGH,CRITICAL --ignore-unfixed breach-checker-frontend:prod

breach-checker-frontend:prod (alpine 3.24.4)
============================================
Total: 13 (HIGH: 13, CRITICAL: 0)

PS C:\Users\Student_PL\Documents\mw_Cyb_4\breach-checker> docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/ aquasec/trivy:0.76.0 image --severity HIGH,CRITICAL --ignore-unfixed breach-checker-backend:prod


breach-checker-backend:prod (debian 13.8)
=========================================
Total: 7 (HIGH: 7, CRITICAL: 0)

PS C:\Users\Student_PL\Documents\mw_Cyb_4\breach-checker> docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/ aquasec/trivy:0.76.0 image --severity HIGH,CRITICAL --ignore-unfixed breach-checker-backend:dev

breach-checker-backend:dev (debian 13.8)
========================================
Total: 7 (HIGH: 7, CRITICAL: 0)
