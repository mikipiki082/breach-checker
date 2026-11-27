PS C:\Users\Student_PL\desktop\Lab_wirt_MK\breach-checker> docker compose exec backend pytest -v
================================================ test session starts ================================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0 -- /usr/local/bin/python3.12
cachedir: .pytest_cache
rootdir: /app
collected 12 items

tests/test_check.py::test_leaked_hash_is_found PASSED                                                         [  8%]
tests/test_check.py::test_unknown_hash_is_not_found PASSED                                                    [ 16%]
tests/test_check.py::test_missing_hash_field PASSED                                                           [ 25%]
tests/test_check.py::test_plaintext_password_is_rejected PASSED                                               [ 33%]
tests/test_check.py::test_uppercase_hash_is_normalized PASSED                                                 [ 41%]
tests/test_check.py::test_too_short_hash_is_rejected PASSED                                                   [ 50%]
tests/test_check.py::test_non_hex_hash_is_rejected PASSED                                                     [ 58%]
tests/test_check.py::test_body_without_json_is_rejected PASSED                                                [ 66%]
tests/test_check.py::test_uppercase_hash_is_found PASSED                                                      [ 75%]
tests/test_check.py::test_invalid_length_hash_rejected PASSED                                                 [ 83%]
tests/test_check.py::test_non_hex_characters_rejected PASSED                                                  [ 91%]
tests/test_check.py::test_non_json_body_rejected PASSED                                                       [100%]

================================================ 12 passed in 0.19s =================================================



PS C:\Users\Student_PL\desktop\Lab_wirt_MK\breach-checker> docker compose exec backend pytest -v
================================================ test session starts ================================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0 -- /usr/local/bin/python3.12
cachedir: .pytest_cache
rootdir: /app
collected 12 items

tests/test_check.py::test_leaked_hash_is_found PASSED                                                         [  8%]
tests/test_check.py::test_unknown_hash_is_not_found PASSED                                                    [ 16%]
tests/test_check.py::test_missing_hash_field PASSED                                                           [ 25%]
tests/test_check.py::test_plaintext_password_is_rejected PASSED                                               [ 33%]
tests/test_check.py::test_uppercase_hash_is_normalized FAILED                                                 [ 41%]
tests/test_check.py::test_too_short_hash_is_rejected PASSED                                                   [ 50%]
tests/test_check.py::test_non_hex_hash_is_rejected PASSED                                                     [ 58%]
tests/test_check.py::test_body_without_json_is_rejected PASSED                                                [ 66%]
tests/test_check.py::test_uppercase_hash_is_found FAILED                                                      [ 75%]
tests/test_check.py::test_invalid_length_hash_rejected PASSED                                                 [ 83%]
tests/test_check.py::test_non_hex_characters_rejected PASSED                                                  [ 91%]
tests/test_check.py::test_non_json_body_rejected PASSED                                                       [100%]

===================================================== FAILURES ======================================================
_________________________________________ test_uppercase_hash_is_normalized _________________________________________

client = <FlaskClient <Flask 'app'>>

    def test_uppercase_hash_is_normalized(client):
        # Ten sam skrót zapisany wielkimi literami - backend musi go znormalizować (.lower())
        response = client.post("/check", json={"hash": LEAKED.upper()})
>       assert response.status_code == 200
E       assert 400 == 200
E        +  where 400 = <WrapperTestResponse streamed [400 BAD REQUEST]>.status_code

tests/test_check.py:33: AssertionError
___________________________________________ test_uppercase_hash_is_found ____________________________________________

client = <FlaskClient <Flask 'app'>>

    def test_uppercase_hash_is_found(client):
        # Skrót wielkimi literami powinien zostać znormalizowany (.lower()) i poprawnie znaleziony
        response = client.post("/check", json={"hash": LEAKED.upper()})
>       assert response.status_code == 200
E       assert 400 == 200
E        +  where 400 = <WrapperTestResponse streamed [400 BAD REQUEST]>.status_code

tests/test_check.py:54: AssertionError
============================================== short test summary info ==============================================
FAILED tests/test_check.py::test_uppercase_hash_is_normalized - assert 400 == 200
FAILED tests/test_check.py::test_uppercase_hash_is_found - assert 400 == 200
=========================================== 2 failed, 10 passed in 0.31s ============================================





HTTP 500


PS C:\Users\Student_PL\desktop\Lab_wirt_MK\breach-checker> docker compose ps -a
NAME                        IMAGE                     COMMAND                  SERVICE    CREATED          STATUS                      PORTS
breach-checker-backend-1    breach-checker-backend    "flask --app app run…"   backend    12 minutes ago   Exited (1) 2 seconds ago
breach-checker-db-1         postgres:16-alpine        "docker-entrypoint.s…"   db         12 minutes ago   Exited (0) 41 seconds ago
breach-checker-frontend-1   breach-checker-frontend   "/docker-entrypoint.…"   frontend   12 minutes ago   Up 12 minutes               0.0.0.0:8080->80/tcp, [::]:8080->80/tcp


PS C:\Users\Student_PL\desktop\Lab_wirt_MK\breach-checker> docker inspect --format '{{.State.Status}} {{.State.ExitCode}}' breach-checker-backend-1
exited 1

