# ao_dh

Repozytorium zawiera pakiet tworzący roboty o parametrach w notacji D-H

## Pliki źródłowe

Pakiet składa się z pięciu plików
* _zadany.launch_    
-Służy do wizualizacji robota o danych parametrach
* _ruch.launch_    
-Służy do wizualizacji robota ruchomego
* _ao_dh.urdf_    
-Zawiera w sobie model robota statycznego
* _ao_dh_ruch.urdf_    
-Zawiera w sobie model robota ruchomego
* _convert.cpp_    
-Plik przekształca zadane parametry w notacji D-H na parametry wykorzystywane w plikach urdf

## Uruchamianie
Aby uruchomić model robota statycznego należy użyć komendy 
`roslaunch ao_dh zadany.launch` 
Aby uruchomić model robota ruchomego należy użyć komendy 
`roslaunch ao_dh ruch.launch` 
Aby uruchomić konwerter `./devel/lib/ao_dh/convert` 

## Komunikacja

Graf komunikacji dla robota statycznego

![](http://imgshare.free.fr/uploads/a9456b946f.png)

Graf dla robota ruchomego
![](http://imgshare.free.fr/uploads/45b405fdef.png)