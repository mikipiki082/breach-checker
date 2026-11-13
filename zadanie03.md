1) PS C:\Users\Student_PL\Desktop\Lab_wirt_MK\brach-checker> docker inspect --format '{{json .Config.Labels}}' mikolaj-frontend:v1
{"autor":"Mikołaj Kortus","data":"2026-11-06","maintainer":"NGINX Docker Maintainers <docker-maint@nginx.com>"}

PS C:\Users\Student_PL\Desktop\Lab_wirt_MK\brach-checker> docker history mikolaj-frontend:v1
IMAGE          CREATED         CREATED BY                                      SIZE      COMMENT
e41c00272d36   2 minutes ago   EXPOSE [80/tcp]                                 0B        buildkit.dockerfile.v0
<missing>      2 minutes ago   RUN /bin/sh -c htmlhint /usr/share/nginx/htm…   4.1kB     buildkit.dockerfile.v0
<missing>      2 minutes ago   COPY . /usr/share/nginx/html # buildkit         32.8kB    buildkit.dockerfile.v0
<missing>      2 minutes ago   RUN /bin/sh -c apk add --no-cache nodejs npm…   99.3MB    buildkit.dockerfile.v0
<missing>      2 minutes ago   LABEL autor=Mikołaj Kortus data=2026-11-06      0B        buildkit.dockerfile.v0
<missing>      14 hours ago    RUN /bin/sh -c set -x     && apkArch="$(cat …   52.4MB    buildkit.dockerfile.v0
<missing>      14 hours ago    ENV ACME_VERSION=0.4.1                          0B        buildkit.dockerfile.v0
<missing>      14 hours ago    ENV NJS_RELEASE=1                               0B        buildkit.dockerfile.v0
<missing>      14 hours ago    ENV NJS_VERSION=1.0.2                           0B        buildkit.dockerfile.v0
<missing>      15 hours ago    CMD ["nginx" "-g" "daemon off;"]                0B        buildkit.dockerfile.v0
<missing>      15 hours ago    STOPSIGNAL SIGQUIT                              0B        buildkit.dockerfile.v0
<missing>      15 hours ago    EXPOSE map[80/tcp:{}]                           0B        buildkit.dockerfile.v0
<missing>      15 hours ago    ENTRYPOINT ["/docker-entrypoint.sh"]            0B        buildkit.dockerfile.v0
<missing>      15 hours ago    COPY 30-tune-worker-processes.sh /docker-ent…   16.4kB    buildkit.dockerfile.v0
<missing>      15 hours ago    COPY 20-envsubst-on-templates.sh /docker-ent…   12.3kB    buildkit.dockerfile.v0
<missing>      15 hours ago    COPY 15-local-resolvers.envsh /docker-entryp…   12.3kB    buildkit.dockerfile.v0
<missing>      15 hours ago    COPY 10-listen-on-ipv6-by-default.sh /docker…   12.3kB    buildkit.dockerfile.v0
<missing>      15 hours ago    COPY docker-entrypoint.sh / # buildkit          8.19kB    buildkit.dockerfile.v0
<missing>      15 hours ago    RUN /bin/sh -c set -x     && addgroup -g 101…   5.75MB    buildkit.dockerfile.v0
<missing>      15 hours ago    ENV DYNPKG_RELEASE=1                            0B        buildkit.dockerfile.v0
<missing>      15 hours ago    ENV PKG_RELEASE=1                               0B        buildkit.dockerfile.v0
<missing>      15 hours ago    ENV NGINX_VERSION=1.31.8                        0B        buildkit.dockerfile.v0
<missing>      15 hours ago    LABEL maintainer=NGINX Docker Maintainers <d…   0B        buildkit.dockerfile.v0
<missing>      16 hours ago    CMD ["/bin/sh"]                                 0B        buildkit.dockerfile.v0
<missing>      16 hours ago    ADD alpine-minirootfs-3.24.4-x86_64.tar.gz /…   9.09MB    buildkit.dockerfile.v0

starsze wpisy są z obrazu bazowego a nowsze z mojego docker file-a
niektóre warstwy mają 0B bo modyfikują tylko ustawienia konfiguracyjne i nie zmieniają struktury plików na dysku
LABEL maintainer został bo został odziedziczony z obrazu bazowego



2) front1: Fri Nov  6 09:58:53 UTC 2026
front2: Fri Nov  6 09:58:53 UTC 2026
PS C:\Users\Student_PL\desktop\Lab_wirt_MK\brach-checker> docker ps
CONTAINER ID   IMAGE                 COMMAND                  CREATED          STATUS          PORTS                                     NAMES
8d7f061e3b99   mikolaj_frontend:v2   "/docker-entrypoint.…"   54 seconds ago   Up 53 seconds   0.0.0.0:8081->80/tcp, [::]:8081->80/tcp   front2
f757e76bacd8   mikolaj_frontend:v2   "/docker-entrypoint.…"   2 minutes ago    Up 2 minutes    0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   front1

bo to jest data utworzenia obrazu


3) root   /usr/share/nginx/html;

bo mamy taką ścieżkę w COPY


4)PS C:\Users\Student_PL\Desktop\Lab_wirt_MK\brach-checker> docker exec fronterror ls /usr/share/nginx
html
index.html
script.js
style.css
PS C:\Users\Student_PL\Desktop\Lab_wirt_MK\brach-checker> docker exec fronterror ls /usr/share/nginx/html
50x.html
build.txt
index.html


index.html z /usr/share/nginx/html bo to domyślna ścieżka nginxowa
COPY . /usr/share/nginx/ jest poprawne składniowo więc docker nic nie wyrzucił