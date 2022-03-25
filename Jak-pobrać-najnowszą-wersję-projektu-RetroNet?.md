# Pobieranie projektu
RetroNet jest składowany na chmurze za pośrednictwem narzędzia kontroli wersji o nazwie Unity Collaborate. Żeby móc pobrać projekt trzeba:
1. Pobrać UnityHub, wersja nie powinna mieć znaczenia ([link tutaj](https://public-cdn.cloud.unity3d.com/hub/prod/UnityHubSetup.exe)).
2. Pobrać Unity w wersji 2020.3.23f1. Bardzo ważne jest, żeby wersja się dokładnie zgadzała.
- Jeśli poprawnie zainstalowano Unity Hub, to można skopiować ten link i wkleić go do przeglądarki, co pobierze unity za pośrednictwem Huba: _unityhub://2020.3.23f1/c5d91304a876_
- Można [wejść na tę stronę](https://unity3d.com/get-unity/download/archive), wybrać zakładkę Unity 2020.x, przescrollować w dół i kliknąć na zielony guzik, żeby pobrać przez Hub albo pobrać .exe ręcznie.
![image](https://user-images.githubusercontent.com/47242341/160207214-cc2c070c-d5ec-4683-b7dc-dd8b3fa0948a.png)


3. Zalogować się na UnityHub danymi logowania, które są widoczne na kanale **#ogloszenia** na naszym Discordzie.
4. Kliknąć Refresh Cloud Projects (jeśli nie będzie nic widać).
5. Kliknąć na RetroNet z listy projektów.
![image](https://user-images.githubusercontent.com/47242341/160203131-a82593d3-8832-49eb-8309-ad147b153fb0.png)

# Upewnianie się, że mamy do czynienia z najnowszą wersją
Jako głównego narzędzia kontroli wersji używamy Unity Collaborate. Żeby korzystać z najnowszej wersji projektu musimy:
1. Kliknąć na guzik Collaborate, zalogować się jeśli trzeba i pobrać najnowszy commit jeśli trzeba. U mnie jest już najnowsza wersja, więc jest napisane "up to date"
![image](https://user-images.githubusercontent.com/47242341/160204785-251a8b42-360d-4565-899b-e7362838b37a.png)
2. Jeśli są jakieś zmiany - pobrać je wszystkie klikając na "Download".

# Co to jest Unity Collaborate?
## Jeśli ktoś nie obsługiwał gita albo innego narzędzia kontroli wersji
Pracując nad projektem Unity, trzymamy jego najnowszą wersję w chmurze. Ktoś kto nie posiada jeszcze najnowszej wersji może pobrać najnowsze zmiany i ulepszyć swój projekt na dysku do najbardziej aktualnej wersji. Collaborate pokazuje powiadomienie jeśli wersja z którą pracujemy nie jest najnowszą. Kiedy jedna osoba wprowadzi zmiany do projektu i chce zakończyć na dziś pracę, to może zrobić commit czyli przesłać wprowadzone zmiany do zapisanej w chmurze wersji. To spowoduje, że najnowsza wersja projektu się zmieni i każdy będzie musiał wzbogacić zapisany na swoim dysku projekt o wprowadzone zmiany.
W 90% przypadków idzie wszystko pomyślnie, a w pozostałych 10% występuje merge conflict, czyli próba nadesłania tych samych (albo w jakiś sposób zależnych od siebie) plików przez dwie inne osoby, które akurat pracowały nad projektem w tym samym momencie. Inne narzędzia kontroli wersji mają różne fajne metody na radzenie sobie z tym - Collaborate pozwala tylko cofać wybrane pliki do poprzedniej wersji i generalnie narzuca zasadę "kto pierwszy ten lepszy".

## Jeśli ktoś kojarzy gita albo inne narzędzie kontroli wersji
Unity Collaborate działa podobnie do gita, ale trochę gorzej. Jest tylko jeden branch i nie można podglądać zmian w kodzie. Pomimo tego, że Collaborate jest dość wybrakowany, to jest bardzo prosty w obsłudze i radzi sobie dobrze z dużymi plikami - podobne możliwości oferuje system LFS dla GitHuba albo Plastic SCM, ale ilość dostępnego miejsca i użytkowników jest ograniczona. Za zwiększenie tych limitów trzeba płacić, co obecnie wykracza poza możliwości koła.
