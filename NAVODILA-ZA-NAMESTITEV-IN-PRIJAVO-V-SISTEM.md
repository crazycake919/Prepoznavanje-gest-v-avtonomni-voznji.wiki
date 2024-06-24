# Namestitev programa za nadziranje spotify v avtonomni vožnji
1. Naložite folder "main_projekt" iz GitHub repozitorija
1. Oprite terminal in se prestavite v ta folder
1. Zaženite .bat file z ukazom ".\run_files.bat"

![image](https://github.com/crazycake919/Prepoznavanje-gest-v-avtonomni-voznji/assets/95070076/e7f896d9-478a-4eb2-a319-62bf7f28bc9e)


***
Zdaj bi se morala zagnati dva terminala in po nekaj sekundah tudi aplikacija.
Eno okno je Flask app, ki komunicira z spotify, odpre se tudi na localhost, drugo okno pa Tkinter aplikacija z katero upravljamo Spotify.

![image](https://github.com/crazycake919/Prepoznavanje-gest-v-avtonomni-voznji/assets/95070076/e2ca922e-8ee2-400f-9df3-1e9182af967c)

***
4. Ko se odpre Tkinter aplikacije, lahko kliknemo na gumb "AUTHORIZE", ki nas posle na spletno stran od Spotify, kjer se lahko prijavimo.

![image](https://github.com/crazycake919/Prepoznavanje-gest-v-avtonomni-voznji/assets/95070076/dc3823f5-b63b-4d9d-9b19-f12a84724f4e)

5. Po prijavi lahko začnemo uporabljati aplikacijo. Pokažemo gesto.

***
Ne pozabiti, da mora biti zagnan tudi Spotify.
# Trenining modela na svojih podatkih
1. Naložite "Train" folder iz GitHub repozitorija
1. Ustvarite "config.yaml" datoteko, kjer napišete lokacijo datotek za trening in validacijo, prav tako zapišemo imena razredov in njihovo številko

![image](https://github.com/crazycake919/Prepoznavanje-gest-v-avtonomni-voznji/assets/95070076/aac24325-65af-45a4-a001-eecc2fbe8ffc)

3. Zaženemo Python skripto, vendar pazimo, da imamo naloženo vnaprej treniran model in potrebne knjižnjice
