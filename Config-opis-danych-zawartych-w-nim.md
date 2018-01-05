#Konfiguracja sieci:
#Adres IP (dla automatycznej konfiguracji sieci piszemy: NET_IP=auto) najpierw można wstawić auto a po podłączenu odczytać jakie ip przydzielił router i zapisać je c configu zamiast auto i w routerze zarezerwować ten adres. jak poniżej przykładowo.
NET_IP=192.168.1.15
#Adres MAC (w hex):
NET_MAC=1A1B1C1D1E1F
#Adresy pozostałe dobrze zapisać dane 
NET_BRAMA=192.168.22.1
NET_MASKA=255.255.255.0
NET_DNS=192.168.22.1



Parametry dmuchawy:
DM_OFFSET = 0
DM_INWERSJA_PWM = 0
DM_MODULACJA = 0
#jesli 0 - brak detektora lub detektor przed bezpiecznikiem od peryferiow
DETEKTOR_TESTUJE_BEZPIECZNIK=1
Parametry modulacji (gdy DM_MODULACJA = 1):
DM_ROZRUCH_CZAS = 3
DM_ROZRUCH_MOC = 60
DM_PLUS_CZAS = 3
DM_PLUS_MOC = 20
DM_DOPALANIE_CZAS = 2
DM_DOPALANIE_MOC = 80
DM_TLO_MOC = 34

#przyklad mapowania czujnika dallas:
#identyfikatory - numery czujnikow dostępne pod adresem
#http://adres_ip_lucjana/dallas - wyświetli nam listę wszystkich znalezionych czujników dallas
#wpisujemy numery w pomiędzy nawiasy kwadratowe jak poniżej wg. podłączenia w instalacji 
TPIEC=DALLAS[28FF060BA4150165]
TZEW=DALLAS[28A4CB8B0900000F]
TPOWROT=DALLAS[2858588C0900007F]
TPODAJNIK=DALLAS[285B488C0900005A]
TCWU=DALLAS[28B5078C090000E6]
TWEW=DALLAS[28FF6F16A4150122]
T1=DALLAS[2896528C0900004E]
T2=DALLAS[28B5078C090000E6]


# mapowanie modułu termopary. termopara max6675 nie jest podatna na uziemienie jak MAX31855. przy zakupie zawsze kupować w rurce osłonowej (bez osłony są podatne na uszkodzenie w wylocie do komina.
#TSPALINY = MAX31855[0]
TSPALINY = MAX6675[0]
# zmapowanie na pinie CS=48 i z wlaczonym filtrowaniem
TSPALINY = MAX6675[48.1]

#przyklad dodania offsetu -10.0 deg do T1
#OFFSET_T1=-100





#zabezpieczenie przed cofaniem sie żaru
#jesli TPODAJNIK wzrosnie powyzej T_MAX, uruchamia sie podajnik 
#na czas wyrzutu paliwa z podajnika 5min. i uruchamia sie alarm
PODAJNIK_CZAS_WYRZUTU = 3
PODAJNIK_T_MAX = 65
#jesli TPODAJNIK wzrosnie powyzej T_WYSOKA,
#uruchamia sie cykle 30s (* max ilosc powtorek jesli ustawiono) podnoszenia zaru
PODAJNIK_CZAS_PODNOSZENIA = 30
PODAJNIK_T_WYSOKA_POWTORKI = 0
PODAJNIK_T_WYSOKA = 55




#czas w sekundach potrzebny do oproznienia pełnego zasobnika w planach jest zastosowanie czujnika poziomu paliwa w zbiorniku.
PODAJNIK_CZAS_DO_OPROZNIENIA = 69000
#aktualny czas pozostaly do oproznienia zasobnika w sekundach
#UWAGA! po uruchomieniu zliczamy od tej wartosci
# (domyslnie 50% zasobnika) i tracimy poziom zasobnika!!
# poziom zasobnika ustawiac najlepiej przez WWW
#PODAJNIK_CZAS_PODAJNIKA = 34500
#procent ponizej ktorego ma wystapic alarm pustego zasobnika
#PODAJNIK_ALARM_MIN=15
#stała zalezna od opału w g./min.
PODAJNIK_PREDKOSC_PODAWANIA = 240

#zabezpieczenie przed zbyt wysoka temperatura pieca
PIEC_T_MAX = 90

#temperatura zalaczenia pomp
PIEC_T_MIN = 35



#tryb pracy pieca RECZNY,AUTO
PIEC_TRYB = AUTO
#jesli piec ma automatycznie startowac po uruchomieniu - ustawiamy AUTO
#w trybie recznym mozna wlaczac (1) lub wylaczac urzadzenia (0)
#OUT_PODAJNIK=1
#OUT_POMPACO=0
#OUT_POMPACWU=0
#OUT_POMPACWU2=0
#OUT_POMPACYRK=0
#moc wentylatora 50%:
#OUT_WENTYLATOR=50

#algorytm pracy palnika - RR,RRM,RRM2,ZASYPOWY,WYLACZONY,... korzystam z układu wielomocy RRM2 dobrze sie sprawuje.

PIEC_ALGORYTM = RRM2
#temperaturę jaką ma piec utrzymywać
PIEC_ZADANA = 76
#uwaga histereza pieca * 0.1deg
PIEC_HISTEREZA = 0

#parametry algorytmu RR, czas podtrzymania w minutach, reszta w sekundach:
#RR_PODTRZYMANIE_CZAS = 10
#RR_PODTRZYMANIE_PODANIE = 10
#RR_PODTRZYMANIE_POSTOJ = 30
#RR_PODTRZYMANIE_MOC = 40

#RR_PRACA_PODANIE = 2
#RR_PRACA_POSTOJ = 5
#RR_PRACA_MOC = 23

#rrm 
# 1 - wlaczone tlo, 2 - dopalanie
RRM_TLO_WLACZONE=1
RRM_TLO_MOC=20
RRM_TLO_CZAS_PODANIE=10
# w min.
RRM_TLO_CZAS=15
#jesli tlo podbije TPIEC 5deg ponad zadana przechodzimy w podtrzymanie
RRM_MAX_PRZEBICIE_TLO=5
# dopalanie 150s 30%
RRM_DOPALANIE_MOC=30
RRM_DOPALANIE_CZAS=150




#PONIŻEJ DODANY MODÓŁ WIELOMOCOWY  RRM2

#1 - tryb wielomocowy dla RRM2
RRM_WIELE_MOCY=1
#moce od 0 (najmniejsza) do 5 (najwieksza)
#moc 0 domyslna
RRW_PODANIE0=4
RRW_POSTOJ0=18
RRW_NADMUCH0=60
#moc 1
RRW_PODANIE1=4
RRW_POSTOJ1= 10
RRW_NADMUCH1=70
#histereza o ile stopni od zadanej ma się załączyć dana konfiguracja mocy np 20 to 2 stopnie od ustawienia 30 to 3 stopnie itd.
RRW_HISTEREZA1=20
#moc 2
RRW_PODANIE2=4
RRW_POSTOJ2= 11
RRW_NADMUCH2=80
RRW_HISTEREZA2=30
#moc 3
RRW_PODANIE3=4
RRW_POSTOJ3= 9
RRW_NADMUCH3=90
RRW_HISTEREZA3=40
#moc 4
RRW_PODANIE4=5
RRW_POSTOJ4= 9
RRW_NADMUCH4=98
RRW_HISTEREZA4=50
#moc 5
RRW_PODANIE4=6
RRW_POSTOJ4= 8
RRW_NADMUCH4=100
RRW_HISTEREZA4=60



tryb pracy pompy co (ECOAL,BRULI,ZIMA,LATO)
CO_TRYB = ZIMA
algorytm pracy pomy CO (CIAGLY,CYKLICZNY)
CO_ALGORYTM = CIAGLY