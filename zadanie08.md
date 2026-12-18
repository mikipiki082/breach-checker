#14 [lint 5/5] RUN htmlhint index.html
#14 0.153 
#14 0.161    /site/index.html
#14 0.162       L3 |<h1>
#14 0.162           ^ Tag must be paired, missing: [ </h1> ], start tag match failed [ <h1> ] on line 3. (tag-pair)
#14 0.162 
Dockerfile:6
#14 0.163 Scanned 1 files, found 1 errors in 1 files (10 ms)
#14 ERROR: process "/bin/sh -c htmlhint index.html" did not complete successfully: exit code: 1
------
 > [lint 5/5] RUN htmlhint index.html:
0.153 
0.161    /site/index.html
0.162       L3 |<h1>
0.162           ^ Tag must be paired, missing: [ </h1> ], start tag match failed [ <h1> ] on line 3. (tag-pair)
0.162 
0.163 Scanned 1 files, found 1 errors in 1 files (10 ms)
------

--------------------

   4 |     WORKDIR /site

   5 |     COPY index.html style.css script.js ./

   6 | >>> RUN htmlhint index.html

   7 |     

   8 |     # --- Etap 2: obraz końcowy - sam nginx i pliki strony ---

--------------------

failed to solve: process "/bin/sh -c htmlhint index.html" did not complete successfully: exit code: 1
https://github.com/mikipiki082/breach-checker/actions/runs/48775794215/job/149953482302



https://github.com/mikipiki082/breach-checker/actions/runs/48778550397




2.---------------
https://github.com/mikipiki082/breach-checker/actions/runs/48779670408