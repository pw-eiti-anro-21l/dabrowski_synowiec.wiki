# Projekt 1:

## Istotne pliki:

***
Stworzone i przedstawione niżej pliki znajdują się w katalogu lab2

* DH.json - plik zawierający parametry macierzy Denavita-Hartenberga:

`{`
	`"i1": [0, 1, 0, 1.57],`
	`"i2": [0, 2, 1.57, 1.57],`
	`"i3": [0, 3, 1.57, 0]`
`}`

* DHtoURDF.py - konwerter wartości DH do wartości używanych w pliku URDF. Korzysta z funkcji pakietu math i mathutils takich jak: 

`mathutils.Matrix.Rotation`
    `mathutils.Matrix.Translation`
    `dh.to_euler()`
    `dh.to_translation()`

i zapisuje przeliczone parametry do pliku URDF.yaml.

* myrobot.urdf.xacro.xml i myrobot_dynamic.urdf.xacro.xml - pliki służące do wizualizacji odpowiednio robota z zablokowanymi i ruchomymi stawami. Przyjmują parametry z pliku URDF.yaml.

* myrobot.rviz - ustawienia okna programu rviz.

* lab2_rviz.launch.py, lab2_static.launch.py, lab2_dynamic.launch.py - pliki launchowe, które odpowiadają za uruchamianie rviza oraz odpowiednio robota statycznego i dynamicznego. W przypadku robota z zablokowanymi stawami uruchamiają node `"robot_state_publisher"`, a z ruchomymi dodatkowo uruchamiają node `"joint_state_publisher_gui"`.
## Uruchamianie:

***
Aby uruchomić projekt należy otworzyć dwie konsole, udać się do lokalizacji workspace root, source'ować workspace komendą `. install/setup.bash` i uruchomić następująco:
* w pierwszej konsoli plik lab2_rviz.launch.py do wizualizacji robota
* w drugiej konsoli plik lab2_static.launch.py, lub lab2_dynamic.launch.py, w zależności od tego, która wersja robota nas interesuje.
## Struktura

***

 
