## Struktura Projektu

Projekt składa się z następujących plików i katalogów:

- `main-rich.py`: Główny skrypt Pythona, który zawiera logikę programu.
- `data/`: Katalog zawierający pliki JSON z danymi faktur.
- `requirements.txt`: Plik zawierający wymagane biblioteki Pythona.
- `README.md`: Plik zawierający instrukcje dla użytkowników na temat korzystania z programu.

## Trudności i Wyzwania

Podczas implementacji projektu napotkaliśmy na kilka trudności i wyzwań:

1. **Obsługa błędów**: W przypadku błędów w danych wejściowych, program musi obsługiwać te błędy i informować użytkownika o problemie. To wymagało dodatkowej logiki obsługi błędów w kodzie.

2. **Obsługa sygnałów**: Program musi obsługiwać sygnał SIGINT (wysyłany, gdy użytkownik naciska Ctrl+C), aby zakończyć działanie programu bez wyświetlania stosu wywołań. To wymagało dodatkowego kodu do obsługi sygnałów.

3. **Kompatybilność kolorów**: Biblioteka Rich, używana do formatowania wyjścia konsoli, nie obsługuje wszystkich kolorów na wszystkich terminalach. To wymagało dodatkowego testowania i dostosowywania kodu, aby zapewnić kompatybilność kolorów na różnych terminalach.

4. **Pobieranie danych z API**: Program musi pobierać dane z API dla płatności dokonywanych w sobotę lub niedzielę. To wymagało dodatkowej logiki w kodzie, aby prawidłowo obsłużyć te przypadki i zapewnić, że dane są pobierane w odpowiedni sposób.

5. **Zmiana bibliotek**: Początkowo używaliśmy biblioteki `curses` do obsługi interfejsu użytkownika, ale napotkaliśmy problemy z uruchamianiem aplikacji w systemie Windows z powodu niekompatybilności między `curses` a `TERMINFO` w systemie Windows. W rezultacie, zdecydowaliśmy się na zmianę biblioteki na `rich`, która jest bardziej kompatybilna z różnymi systemami operacyjnymi.

6. **Zrozumienie wymagań i działania programu**: Zrozumienie, jak program ma działać i jakie są wymagania zadania, było wyzwaniem. Wymagało to dokładnej analizy wymagań i testowania różnych scenariuszy, aby upewnić się, że program działa poprawnie.

7. **Obsługa pamięci podręcznej**: Aby uniknąć zbędnych zapytań do API NBP, zaimplementowaliśmy mechanizm pamięci podręcznej. Dzięki temu, jeśli program już raz pobrał dane dla określonej daty, nie musi tego robić ponownie, co przyspiesza działanie programu i zmniejsza obciążenie API.

8. **Obsługa argumentów `-h` i `--help`**: Dodaliśmy obsługę argumentów `-h` i `--help`, które wyświetlają pomoc dla użytkownika.
9. **Wyświetlanie wyników działania programu**: Jednym z największych wyzwań było wyświetlanie wyników działania programu w sposób przejrzysty i spójny. Zdecydowaliśmy się na użycie biblioteki `rich` do tworzenia tabel, które są łatwe do odczytania i zawierają wszystkie niezbędne informacje. To wymagało jednak dodatkowej pracy nad formatowaniem i stylizacją tabel, aby zapewnić, że są one jak najbardziej czytelne dla użytkowników.