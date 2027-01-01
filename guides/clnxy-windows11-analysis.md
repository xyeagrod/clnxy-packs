# Optymalizacja Clnxy w Windows 11

**Zacznij od jednego planu.** W Clnxy wybierz **Optymalizacja → Optymalizacja Clnxy**. Odpowiedz na pytania, przejrzyj zmiany w panelu po prawej i sprawdź ostrzeżenia. Po akceptacji przycisk **Optymalizuj** uruchamia cały wybrany zestaw. Otwarcie ankiety lub analizy nie zmienia ustawień.

## Przed zatwierdzeniem

| Obszar | Co sprawdzić |
|---|---|
| Druk i Bluetooth | Uwzględnij druk do PDF, odłączone słuchawki, kontrolery i potrzeby innych osób na tym komputerze. Zmiany usług dotyczą wszystkich kont. Jeśli masz wątpliwości, wybierz „Nie wiem”. |
| Logowanie | Sprawdź listę rozpoznanych aplikacji. Gdy pojawi się pytanie o synchronizację, „Tak” lub „Nie wiem” zachowuje rozpoznanych klientów chmury. Zmiana autostartu działa od następnego logowania. |
| Wygląd i widżety | Możesz zachować animacje i cienie. Wyłączenie widżetów Clnxy dotyczy także górnego paska menu. Ich układ zostaje zapisany. |
| Gry | Odpowiedź o graniu decyduje o Trybie gry i optymalizacjach gier w oknie. Osobno rozważ klipy w tle i otwieranie Game Bar padem. |
| Wybór GPU | Pytanie pojawi się tylko dla jednej zgodnej, zamkniętej gry z rozpoznaną preferencją Windows na komputerze z kilkoma kartami. Przed zmianą sprawdź tytuł, a po ponownym uruchomieniu gry sprawdź używaną kartę. |
| Zasilanie | Wyższa wydajność może zwiększyć temperaturę, hałas i pobór energii. Wybór całego planu zasilania może zmienić też czas uśpienia. Oszczędzanie na baterii wymaga osobnej zgody. |

Dostępność opcji zależy od komputera. Gdy system oczekuje na restart po aktualizacji, zapisz pracę, uruchom komputer ponownie i odśwież plan. W razie braku zasilania sieciowego lub aktywnego oszczędzania energii Clnxy pomija preferencję GPU i przejście na wyższą wydajność zasilania sieciowego.

## Jak czytać wyniki

**Spis optymalizacji** pokazuje bieżący plan, warunki i skutki. W **Analizie Clnxy** znajdziesz szerszy katalog. Liczba tematów i liczba odczytów nie określają liczby zmian w Windows.

1. Wybierz **Wymaga uwagi**, żeby zacząć od ostrzeżeń. Przy każdej pozycji sprawdź godzinę odczytu i warunki pominięcia.
2. Użyj filtra **Powiązane z planem**, aby połączyć zalecenia z decyzjami w ankiecie. Instrukcje dotyczące gier i sterowników mogą wymagać sprawdzenia w odpowiednim programie.
3. Wybierz **Zmierz przez 6 s** podczas występowania problemu. Powtórz próbę w spoczynku. Odczyty zależą od dostępnych liczników Windows. Brak wyniku oznacza brak wystarczających danych.
4. Filtr **Usługi Windows** pokazuje konfigurację, stan i zależności. Sama obecność usługi albo procesu nie przesądza o jego koszcie. Profil nie wyłącza zbiorczo usług, konserwacji, aktualizacji ani zabezpieczeń.

Skan i krótki pomiar działają lokalnie. Otwieranie przewodnika i odsyłaczy do źródeł wymaga sieci. Aplikacja nie pobiera z tej strony poleceń do wykonania.

## Jak sprawdzić, czy jest lepiej

| Objaw | Przed zmianą i po niej |
|---|---|
| Przycięcia w grze | Powtórz tę samą scenę przy takim samym limicie FPS, rozdzielczości i zasilaniu. W **Analizie Premium** porównaj nagrania czasów klatek z PresentMon. Obciążenie silnika 3D nie mówi, jak długa jest kolejka renderowania. |
| Długi start | Po ponownym zalogowaniu zmierz czas do otwarcia tego samego zestawu aplikacji. Uwzględnij pobieranie aktualizacji i synchronizację. |
| Brak pamięci | Porównaj dostępny RAM, zapas pamięci zadeklarowanej i odczyty stron pod takim samym obciążeniem. |
| Problemy z siecią | Krótka próbka pokazuje ruch interfejsu. Do oceny opóźnień użyj osobnego testu sieci w Analizie Premium. |
| Dźwięk w rozmowie | Porównaj domyślne urządzenia do multimediów i rozmów. Okres pracy wyjścia audio nie mierzy opóźnienia całej rozmowy. |

Wykonaj kilka powtórzeń. Jeśli wyniki są bardzo rozbieżne, powtórz test po zakończeniu pobierania aktualizacji lub synchronizacji. Raport Clnxy potwierdza stan ustawień. Wzrost FPS wymaga oddzielnego pomiaru.

## Zatrzymanie i cofanie

**Zatrzymaj** przerywa kolejne kroki. Wykonane zmiany pozostają w kopii. Wybierz **Cofnij optymalizację**, sprawdź pozycje i zatwierdź przywracanie. Po konflikcie z nowszą zmianą sprawdź stan w Windows. Ręczne zmiany wykonane poza Clnxy nie trafiają do kopii.

## Dokumentacja Microsoft

- [Preferencje Game Bar i Trybu gry](https://learn.microsoft.com/en-us/windows/apps/develop/settings/settings-windows-11)
- [Informacje o wydaniach Windows 11 i znanych problemach](https://learn.microsoft.com/en-us/windows/release-health/windows11-release-information)
- [Konfiguracja usług i wyzwalaczy](https://learn.microsoft.com/en-us/windows/win32/api/winsvc/nf-winsvc-queryserviceconfig2w)
- [Role urządzeń audio](https://learn.microsoft.com/en-us/windows/win32/api/mmdeviceapi/nf-mmdeviceapi-immdeviceenumerator-getdefaultaudioendpoint) i [okres pracy urządzenia](https://learn.microsoft.com/en-us/windows/win32/api/audioclient/nf-audioclient-iaudioclient-getdeviceperiod)
- [Priorytet wątku wykonującego zadanie w tle](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-setthreadpriority)
