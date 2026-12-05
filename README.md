# Przekierowanie starej domeny gabinetu

Mała statyczna strona dla `psychodietetyk-piotrowska.pl`. Docelowa strona pozostaje
w repozytorium `dagmarap/dagmarap.github.io` pod `piotrowskapsychoterapia.pl`.

Znane adresy mają natychmiastowe przekierowanie HTML (meta refresh) i canonical.
JavaScript zachowuje parametry zapytania i fragment adresu. Stare artykuły
`/zaburzenia-odzywiania` oraz `/praca-psychodietetyka` trafiają od razu do aktualnych
odpowiedników. `404.html` zachowuje ścieżkę nieznanego adresu (odpowiedź HTTP 404).
Nie jest to przekierowanie serwerowe HTTP 301 — GitHub Pages go nie udostępnia.
HTTPS zapewnia GitHub Pages po przypisaniu starej domeny i wystawieniu certyfikatu.

Plik CNAME należy dodać dopiero po przeniesieniu głównej strony na nową domenę.
