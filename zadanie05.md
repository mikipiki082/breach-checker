 ✔ Container breach-checker-db-1       Healthy                                                                   6.1s
 ✔ Container breach-checker-backend-1  Healthy                                                                  11.2s
 ✔ Container breach-checker-frontend-1 Started


 PS C:\Users\Student_PL\desktop\Lab_wirt_MK\breach-checker> docker compose ps
NAME                        IMAGE                     COMMAND                  SERVICE    CREATED          STATUS                    PORTS
breach-checker-backend-1    breach-checker-backend    "python app.py"          backend    57 seconds ago   Up 51 seconds (healthy)   5000/tcp
breach-checker-db-1         postgres:16-alpine        "docker-entrypoint.s…"   db         57 seconds ago   Up 57 seconds (healthy)   5432/tcp
breach-checker-frontend-1   breach-checker-frontend   "/docker-entrypoint.…"   frontend   57 seconds ago   Up 46 seconds             0.0.0.0:8080->80/tcp, [::]:8080->80/tcp




docker compose exec db psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');"

PS C:\Users\Student_PL\desktop\Lab_wirt_MK\breach-checker> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":true}

PS C:\Users\Student_PL\desktop\Lab_wirt_MK\breach-checker> docker compose up -d
[+] up 3/3
 ✔ Container breach-checker-db-1       Healthy                                                                   6.2s
 ✔ Container breach-checker-backend-1  Healthy                                                                  11.3s
 ✔ Container breach-checker-frontend-1 Started                                                                  11.4s
PS C:\Users\Student_PL\desktop\Lab_wirt_MK\breach-checker> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":true}

PS C:\Users\Student_PL\desktop\Lab_wirt_MK\breach-checker> docker compose down -v
[+] down 5/5
 ✔ Container breach-checker-frontend-1 Removed                                                                   0.4s
 ✔ Container breach-checker-backend-1  Removed                                                                   3.2s
 ✔ Container breach-checker-db-1       Removed                                                                   0.3s
 ✔ Volume breach-checker_pgdata        Removed                                                                   0.0s
 ✔ Network breach-checker_default      Removed                                                                   0.2s
PS C:\Users\Student_PL\desktop\Lab_wirt_MK\breach-checker> docker compose up -d
[+] up 5/5
 ✔ Network breach-checker_default      Created                                                                   0.0s
 ✔ Volume breach-checker_pgdata        Created                                                                   0.0s
 ✔ Container breach-checker-db-1       Healthy                                                                   6.1s
 ✔ Container breach-checker-backend-1  Healthy                                                                  11.3s
 ✔ Container breach-checker-frontend-1 Started                                                                  11.4s
PS C:\Users\Student_PL\desktop\Lab_wirt_MK\breach-checker> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":false}


