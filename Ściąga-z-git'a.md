## Podstawowe komendy
* `git status` - wyświetla na jednej liście nowe pliki i pliki, które zostały zmodyfikowane
* `git add . ` - dodaje wszystkie zmodyfikowane pliki do stage'a
* `git add sciezka/do/pliku/nazwa_pliku` - dodaje konkretny plik do stage'a
* `git commit -m "obowiazkowy komentarz"` - zatwierdza dodanie zmodyfikowanych plików, wrzuca je do lokalnego repozytorium
* `git push` - wypchnięcie wszystkich lokalnych commitów do repozytorium zdalnego (na serwerze).
W przypadku gdy pracujemy na nowym lokalnym branchu i chcemy go wypchnąć polecenie `git push` zwróci nam błąd, ponieważ nie znajdzie w repozytorium zdalnym odpowiedniego brancha, na którego chcemy wrzucić zmiany. W tym przypadku dostaniemy podpowiedź od git'a, np. `git push --set-upstream origin nazwa_brancha`. To polecenie stworzy nam odpowiedniego brancha w zdalnym repozytorium i wypchnie do niego zmiany. **nazwa_brancha** dobrze by była taka sama jak nazwa brancha lokalnego na którym pracujemy. Trzymanie się takiej konwencji nie wprowadzamy bałaganu do repozytorium.
* `git pull` - pobierze z serwera wszystkie zmiany jakie inni uczestnicy projektu zrobili (i wypchnęli do repozytorium zdalnego) na branchu na którym aktualnie jesteśmy.
* `git checkout nazwa_brancha` - pozwala przełączyć się na innego istniejącego brancha o podanej nazwie
* `git checkout -b nazwa_brancha` - tworzy nowego lokalnego brancha i przełącza się na niego
* `git branch --all` - pozwala wyświetlić wszystkie branche (lokalne i zdalne)
* `git log` - pozwala wyświetlić historię commitów na aktualnym branchu