# turtle_control

Repozytorium zawiera pakiet do sterowania żółwiem z pakietu turtlesim

## Pliki źródłowe

Pakiet składa się z dwóch plików
* _controlstart.launch_ znajdującego się w folderze _launch_, który służy do uruchomienia węzłów żółwia i sterowania
* _control_turtle.cpp_ znajdującej się w folderze _src_. Składa się ona z funkcji `getch()` która umożliwia odczytywanie znaków bezpośrednio z klawiatury, bez potrzeby używania przycisku Enter, poprzez wyłączenie bufora terminalu, oraz z funkcji `main` która na podstawie wciśniętych klawiszy sterowania ('w', 's, 'a', 'd') publikuje odpowiednie wiadomości odbierane następnie przez węzeł żółwia.

## Uruchamianie
Zawartości repozytorium należy skopiować do folderu `<workspace>/src/turtle_control/`, następnie skompilować pliki źródłowe przy użyciu komendy `catkin_make`. Pakiet uruchamiamy komendą `roslaunch turtle_control controlstart.launch`

## Komunikacja

![](https://s21.postimg.org/msvqe8fx3/rosgraph.png)
Węzły komunikują się ze sobą za pomocą `/turtle1/cmd_vel`. Nasz pakiet publikuje wiadomości dotyczące poruszania się żółwia (`cmd_vel`), a tutrlesim ich nasłuchuje