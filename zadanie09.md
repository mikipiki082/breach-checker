log_attempts_total{found="true"} 7.0
log_attempts_total{found="false"} 9.0

Metryki Prometheusa są zazwyczaj udostępniane bez ścisłej autoryzacji wewnątrz klastra. Zapisywanie prefiksów skrótów SHA-1 w metrykach ułatwiłoby atakującemu odgadnięcie, jakich haseł szukają użytkownicy.

Każda unikalna kombinacja etykiet tworzy w Prometheusie osobny szereg czasowy w pamięci. 5-znakowy prefiks szesnastkowy ma 16⁵ = 1 048 576 kombinacji, co błyskawicznie zapchałoby pamięć RAM i spowolniło bazę Prometheusa.

Licznik resetuje się do zera (lub znika do czasu pierwszego żądania z daną etykietą), ponieważ prometheus-client przechowuje stan metryk wyłącznie w RAM-ie procesu Pythona wewnątrz kontenera. Przebudowanie i restart kontenera niszczy stary proces i tworzy nowy z czystym stanem.




https://github.com/mikipiki082/breach-checker/actions/runs/50278227973

Run docker compose logs log | grep "'hash_prefix': '7c4a8'"
time="2026-12-18T10:42:29Z" level=warning msg="The \"GRAFANA_PASSWORD\" variable is not set. Defaulting to a blank string."
log-1  | log: {'time': '2026-12-18T10:42:29+00:00', 'hash_prefix': '7c4a8', 'found': True}


Backend komunikuje się z usługą log asynchronicznie (błąd zapisu logu zazwyczaj nie przerywa zwracania wyniku użytkownikowi). Sprawdzenie logów kontenera log potwierdza, że w środowisku wielokontenerowym działa komunikacja sieciowa między usługami, a sam kontener log poprawnie przetwarza żądania HTTP.





backend-1  | check: hash=bc454... cache=miss
backend-1  | 172.18.0.9 - - [18/Dec/2026 10:51:02] "POST /check HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:51:04] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:51:09] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:51:15] "GET /health HTTP/1.1" 200 -
backend-1  | 172.18.0.5 - - [18/Dec/2026 10:51:15] "GET /metrics HTTP/1.1" 404 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:51:20] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:51:25] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=hit
backend-1  | 172.18.0.9 - - [18/Dec/2026 10:51:28] "POST /check HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:51:30] "GET /health HTTP/1.1" 200 -
backend-1  | 172.18.0.5 - - [18/Dec/2026 10:51:30] "GET /metrics HTTP/1.1" 404 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:51:35] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:51:40] "GET /health HTTP/1.1" 200 -
backend-1  | 172.18.0.5 - - [18/Dec/2026 10:51:45] "GET /metrics HTTP/1.1" 404 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:51:45] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:51:51] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:51:56] "GET /health HTTP/1.1" 200 -
backend-1  | 172.18.0.5 - - [18/Dec/2026 10:52:00] "GET /metrics HTTP/1.1" 404 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:52:01] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:52:06] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:52:11] "GET /health HTTP/1.1" 200 -
backend-1  | 172.18.0.5 - - [18/Dec/2026 10:52:15] "GET /metrics HTTP/1.1" 404 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:52:16] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:52:22] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:52:27] "GET /health HTTP/1.1" 200 -
backend-1  | 172.18.0.5 - - [18/Dec/2026 10:52:30] "GET /metrics HTTP/1.1" 404 -
backend-1  | check: hash=bc454... cache=hit
backend-1  | 172.18.0.9 - - [18/Dec/2026 10:52:32] "POST /check HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:52:32] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:52:37] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:52:42] "GET /health HTTP/1.1" 200 -
backend-1  | 172.18.0.5 - - [18/Dec/2026 10:52:45] "GET /metrics HTTP/1.1" 404 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:52:47] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:52:52] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:52:58] "GET /health HTTP/1.1" 200 -
backend-1  | 172.18.0.5 - - [18/Dec/2026 10:53:00] "GET /metrics HTTP/1.1" 404 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:53:03] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:53:08] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:53:13] "GET /health HTTP/1.1" 200 -
backend-1  | 172.18.0.5 - - [18/Dec/2026 10:53:15] "GET /metrics HTTP/1.1" 404 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:53:18] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:53:23] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:53:29] "GET /health HTTP/1.1" 200 -
backend-1  | 172.18.0.5 - - [18/Dec/2026 10:53:30] "GET /metrics HTTP/1.1" 404 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:53:34] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:53:39] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:53:44] "GET /health HTTP/1.1" 200 -
backend-1  | 172.18.0.5 - - [18/Dec/2026 10:53:45] "GET /metrics HTTP/1.1" 404 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:53:49] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=hit
backend-1  | 172.18.0.9 - - [18/Dec/2026 10:53:50] "POST /check HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:53:54] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:54:00] "GET /health HTTP/1.1" 200 -
backend-1  | 172.18.0.5 - - [18/Dec/2026 10:54:00] "GET /metrics HTTP/1.1" 404 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:54:05] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:54:10] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:54:15] "GET /health HTTP/1.1" 200 -
backend-1  | 172.18.0.5 - - [18/Dec/2026 10:54:15] "GET /metrics HTTP/1.1" 404 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:54:20] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:54:25] "GET /health HTTP/1.1" 200 -
backend-1  | 172.18.0.5 - - [18/Dec/2026 10:54:30] "GET /metrics HTTP/1.1" 404 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:54:31] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:54:36] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:54:41] "GET /health HTTP/1.1" 200 -
backend-1  | 172.18.0.5 - - [18/Dec/2026 10:54:45] "GET /metrics HTTP/1.1" 404 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:54:46] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:54:51] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:54:56] "GET /health HTTP/1.1" 200 -
backend-1  | 172.18.0.5 - - [18/Dec/2026 10:55:00] "GET /metrics HTTP/1.1" 404 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:55:01] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:55:07] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:55:12] "GET /health HTTP/1.1" 200 -
backend-1  | 172.18.0.5 - - [18/Dec/2026 10:55:15] "GET /metrics HTTP/1.1" 404 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:55:17] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=niedostępny
backend-1  | 172.18.0.9 - - [18/Dec/2026 10:55:21] "POST /check HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:55:22] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:55:27] "GET /health HTTP/1.1" 200 -
backend-1  | 172.18.0.5 - - [18/Dec/2026 10:55:30] "GET /metrics HTTP/1.1" 404 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:55:32] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:55:38] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:55:43] "GET /health HTTP/1.1" 200 -
backend-1  | 172.18.0.5 - - [18/Dec/2026 10:55:45] "GET /metrics HTTP/1.1" 404 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:55:48] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:55:53] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:55:58] "GET /health HTTP/1.1" 200 -
backend-1  | 172.18.0.5 - - [18/Dec/2026 10:56:00] "GET /metrics HTTP/1.1" 404 -