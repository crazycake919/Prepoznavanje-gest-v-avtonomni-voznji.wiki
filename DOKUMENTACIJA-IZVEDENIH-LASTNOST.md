# Prepoznavanje gest
Prepoznavanje gest smo dodali z namenom, da uporabnik lahko nadzoruje aplikacijo s pomočjo gest. To smo implementirali z umetno inteligenco. Na bazi slik smo fine-tunali predtreniran model Yolov8. Treniranje se je izvajalo na grafični kartici z podporo CUDA na slikah, ki smo jih sami posneli.
# Prepoznavanje glasu
Poleg gest smo želeli dodati še sekundarni sistem, ki bi omogočal, da uporabnik lahko nadzoruje aplikacijo tudi z glasom, če ne želi uporabljati gest. To smo omogočili s knjižnico TensorFlow v Pythonu. Model smo trenirali na lastnih posnetkih.
# Spotify
Za komunikacijo s Spotifyjem smo uporabili Spotify-API. Ker smo se odločili, da to komunikacijo izvedemo v Pythonu, smo uporabili Flask, ki nam omogoča avtentikacijo s Spotifyjem in pošiljanje različnih zahtevkov.
# Slike in Anotacija
V sklopu predmeta SIS smo sproti posneli slike gest, na koncu smo jih zbrali okoli 700. Slike so bile raznolike, nekatere z obrazi, nekatere brez, ter z vsemi možnimi gestami in na različnih lokacijah. Te slike smo anotirali z orodjem CVAT.
# Augmentacija
Vsako izmed teh slik smo dvakrat avgmentirali, da smo pridobili 2x več slik. Te augmentacije so vključevale spremembo kontrasta, motion blur, RGB shift, odrezovanje, transformacije... Augmentirali smo tudi zvočne posnetke za pitch shift, gaussian noise in time stretch za večjo učno množico.
# Komunikacija med aplikacijo in prejemnikom
Z uporabo MQTT smo ustvarili povezavo med aplikacijo in prejemnikom, kjer aplikacija pošilja prepoznane geste. Namen tega je pridobiti statistiko o prepoznanih gestah. To smo omogočili z uporabo Dockerja in OpenVPN, kjer morata biti aplikacija in prejemnik na istem omrežju. Oba se povežeta na Docker.
# Uporaba Grafane za prikaz prošenj
Za lep prikaz prepoznanih gest smo uporabili Grafano s Prometheusom in cAdvisorjem. To smo naredili za lep prikaz statistike. Prometheus nam omogoča dodajanje števcev, ki smo jih uporabili za štetje posameznih gest. cAdvisor nam pa prikazuje trenutno porabo CPU in RAM-a.
# Konveksna lupina
Okoli geste smo želeli narediti konveksno lupino, da bi bil okvir manjši. Tega smo se lotili z binarnimi operacijami, kot so zapiranje in širjenje, ter algoritmi za iskanje robov, kot je Canny. Najprej smo nad sliko v originalni lupini naredili detekcijo robov, nato pa binarne operacije. Za zadnji korak smo vzeli konturo, ki je najbolj na sredini, in naredili konveksno lupino okoli nje.
