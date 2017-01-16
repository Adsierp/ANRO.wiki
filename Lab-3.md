# lab3

Repozytorium zawiera pakiet wyświetlający położenie końcówki efektora

## Pliki źródłowe

Pakiet składa się z:
* _koncowka.launch_    
-Pokazuje model w rviz i uruchamia potrzebne usługi
* _oblicz_bezposrednio.cpp_    
-Węzeł z usługą wyliczającą pozycję końcową efektora za pomocą wyliczonych wzorów
* _oblicz_kdl.cpp_    
-Węzeł z usługą wyliczającą pozycję końcową efektora za pomocą KDL.
* _bezposrednio.cpp_    
-Węzeł nasłuchujący na /joint_states, wywołujący usługę oblicz_bezposrednio, po czym publikuje marker pokazujący pozycję końcową.
* _przez_kdl.cpp_    
-Węzeł nasłuchujący na /joint_states, wywołujący usługę oblicz_kdl, po czym publikuje marker pokazujący pozycję końcową.

## Uruchamianie
`roslaunch lab3 koncowka.launch` 
Aby wyswietlic koncowke wyliczona bezposrednio
`rosrun lab3 bezposrednio` 
Aby wyswietlic koncowke wyliczona KDL
`rosrun lab3 przez_kdl` 

## Komunikacja


![](https://s21.postimg.org/3kas9uxhz/rosgraph.png)