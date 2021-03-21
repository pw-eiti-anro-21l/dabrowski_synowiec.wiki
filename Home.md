# Projekt 1:

## Istotne pliki:

***
Stworzone i przedstawione niżej pliki znajdują się w katalogu p1

* setup.py - plik został edytowany zgodnie z zaleceniami tutorialu ROS2 Launch System. Pozwala on na wykrycie pliku launch oraz ustawia punkt wejścia na funkcję main kontrolera. Dodano kod:    
`import os`  
`from glob import glob`  
.  
.  
.  
`setup(`  
.  
.  
.  
    `data_files=[`  
.  
.  
.  
        `(os.path.join('share', package_name), glob('launch/*.launch.py'))`  

oraz punkt wejścia `'controller = p1.controller:main'`

* p1l.launch.py - plik napisany od podstaw, uruchamia on node controller i trutlesim_node. Tutaj przekazywane są również parametry, użyte do sterowania żółwiem: "W, S, A, D"

* controller.py - plik napisany od podstaw, jest to publisher, który przekazuje wiadomości node'owi /sim przez topic /turtle1/cdm_vel i dzięki temu umożliwia sterowanie żółwiem. Metody warte wspomnienia to:  
`def custom_params(self):` - metoda pobiera wartości parametrów i przypisuje je do zmiennych klasy.  
`def callback(self):` - metoda publikuje pożądaną wiadomość, w zależności od użytego klawisza.  
## Uruchamianie:

***
Aby uruchomić projekt należy udać się do lokalizacji workspace root, source'ować workspace komendą `. install/setup.bash` i uruchomić plik launch komendą:  
`ros2 launch p1 p1l.launch.py`
## Struktura

***

![](https://user-images.githubusercontent.com/80084106/111920450-54a52e80-8a8f-11eb-99d9-42e44955a42e.jpg)  
Jak można zobaczyć na powyższym grafie, utworzony node /custom_controller publikuje wiadomość msg i poprzez topic /turtle1/cmd_vel wysyła ją do subskrybenta, czyli node'a /sim, który jest po prostu nodem turtlesim_node ze zmienioną nazwą. 