PS C:\Users\Student_PL\desktop\Lab_wirt_MK\breach-checker> docker run --rm aquasec/trivy:latest --version
Version: 0.77.0

breach-checker-backend:prod (debian 13.8)
=========================================
Total: 54 (HIGH: 54, CRITICAL: 0)

breach-checker-frontend:prod (alpine 3.24.4)
============================================
Total: 13 (HIGH: 13, CRITICAL: 0)


breach-checker-backend:prod (debian 13.8)
=========================================
Total: 7 (HIGH: 7, CRITICAL: 0)

breach-checker-frontend:prod (alpine 3.24.4)
============================================
Total: 13 (HIGH: 13, CRITICAL: 0)




backend-1  | FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']


PS C:\Users\Student_PL\desktop\Lab_wirt_MK\breach-checker> docker compose exec backend touch /etc/test
touch: cannot touch '/etc/test': Read-only file system

What's next:
    Debug this Compose error with Gordon → docker ai "help me fix this compose error"
PS C:\Users\Student_PL\desktop\Lab_wirt_MK\breach-checker> docker compose exec backend touch /tmp/test
PS C:\Users\Student_PL\desktop\Lab_wirt_MK\breach-checker> docker compose exec backend grep CapEff /proc/1/status
CapEff: 0000000000000000


PS C:\Users\Student_PL\desktop\Lab_wirt_MK\breach-checker> docker compose exec backend pytest
=================================================== test session starts ===================================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 12 items

tests/test_check.py ............                                                                                    [100%]

=================================================== 12 passed in 0.19s ====================================================



PS C:\Users\Student_PL\desktop\Lab_wirt_MK\lab07_sekret> docker history sekret-demo:plik
IMAGE          CREATED          CREATED BY                                      SIZE      COMMENT
dc34e26a3990   58 seconds ago   RUN /bin/sh -c rm /tmp/klucz.txt # buildkit     8.19kB    buildkit.dockerfile.v0
<missing>      58 seconds ago   RUN /bin/sh -c test -s /tmp/klucz.txt && ech…   4.1kB     buildkit.dockerfile.v0
<missing>      58 seconds ago   COPY klucz.txt /tmp/klucz.txt # buildkit        12.3kB    buildkit.dockerfile.v0
<missing>      4 weeks ago      CMD ["/bin/sh"]                                 0B        buildkit.dockerfile.v0
<missing>      4 weeks ago      ADD alpine-minirootfs-3.22.8-x86_64.tar.gz /…   8.97MB    buildkit.dockerfile.v0

tajny-klucz-mikolaj
