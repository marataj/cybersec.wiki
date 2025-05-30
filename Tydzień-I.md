# 🗓️ Tydzień 1: Podstawy systemów, terminala i sieci  
🔍 **Cel:** Oswojenie się z Linuxem, TCP/IP, usługami, recon

| Dzień | Pokój TryHackMe                  | Komentarz                               |
|-------|----------------------------------|-----------------------------------------|
| 1     | 📦 Introduction to Cyber Security | THM           |
| 2     | 💻 Linux Fundamentals Part 1      | THM            |
| 3     | 🔐 Linux Fundamentals Part 2      | [Reelminder - linux 2](https://reelminder.byst.re/course/0f36aab2-9071-454a-8204-9fe1af89b05a)                |
| 4     | 🧠 Linux Fundamentals Part 3      | [Reelminder - Linux 3 ](https://reelminder.byst.re/course/6e769926-b28e-4e70-af2d-3ce5b4f9d3dc)                   |
| 5     | 🌐 Intro to Networking            | [THM Intro to networking](https://tryhackme.com/room/introtonetworking)   - in progress              |
| 6     | 🛰️ Nmap                          | [Reelminder - nmap tutorial](https://reelminder.byst.re/course/aed3a364-5537-4eca-8b90-71f07de3b701)         |
| 7     | 📓 Notatki + powtórka             | - |


## [Ad. 5 Intro to networking](https://tryhackme.com/room/introtonetworking)

### Model OSI
OSI (Open Systems Interconnection) to model obrazujący schemat komunikacji w sieci.
Model posiada 7 warstw:
- Application - warstwa umożliwiająca korzystanie aplikacjom z sieci. Np. wybieranie inputów w interfejsie użytkownika apki.
- Presentation - kodowanie/szyfrowanie/formatowanie danych do wsyłki. Np. konwersja inputu.
- Session - zarządzanie sesją komunikacji między urządzeniami
- Transport - transmitowanie pakietów/datagramów po konkretnym interfejsie TCP/UDP
- Network - logiczne adresowanie sieci (ip)
- Data Link - adresowanie fizyczne W SIECI (MAC)
- Physical - fizyczna komunikacja - konwersja na binarkę i zarządzanie sprzętem

Do not throw sausage pizza away (od dołu w górę)

#### 🛡️ OSI w cyberbezpieczeństwie

| Warstwa | Zastosowanie w cybersec |
|---------|--------------------------|
| 7 – Aplikacji     | XSS, SQLi, CSRF |
| 6 – Prezentacji   | SSL/TLS, certyfikaty |
| 5 – Sesji         | Session hijacking |
| 4 – Transportowa  | Skanowanie portów, firewall |
| 3 – Sieciowa      | VPN, IP spoofing |
| 2 – Łącza danych  | ARP spoofing, sniffing |
| 1 – Fizyczna      | Taps, interferencje |

##### Enkapsulacja
Dane wędrując w dół (od wartstwy 7 do 1) piramidy OSI zyskują nowe dane w nagłówkach. Proces odwrotn (po odebraniu ramki) nazywamy de-enkapsulacją.
![image](https://github.com/user-attachments/assets/5a28bda0-241a-4133-b3c2-408d532b1fa5)

---

### 🌐 Model TCP/IP – Podstawy Sieci w Praktyce

Model TCP/IP (Transmission Control Protocol / Internet Protocol) to praktyczny, 4-warstwowy model komunikacji sieciowej, stosowany w Internecie. Jest **bardziej realny** niż model OSI i to właśnie na nim opierają się protokoły, których używamy na co dzień.

---

##### 🧱 Warstwy TCP/IP – od najniższej

| Warstwa | Nazwa                 | Odpowiednik w OSI     | Funkcja |
|--------|------------------------|------------------------|---------|
| 4      | **Application**        | Warstwy 5–7 (OSI)      | Protokoły i dane użytkownika |
| 3      | **Transport**          | Warstwa 4 (OSI)        | Dostarczanie danych, kontrola błędów (TCP/UDP) |
| 2      | **Internet**           | Warstwa 3 (OSI)        | Routing, adresy IP |
| 1      | **Network Access**     | Warstwy 1–2 (OSI)      | Dostęp fizyczny do sieci, MAC, Ethernet |

---

#### 🎯 Rola poszczególnych warstw

##### 1. 🧠 **Application Layer**
- Gdzie działa przeglądarka, klient e-mail, SSH, itp.
- Użytkownik korzysta z aplikacji, nie widząc niższych warstw.

##### 2. 📦 **Transport Layer**
- Zapewnia niezawodne (TCP) lub szybkie (UDP) dostarczanie danych.
- Dzieli dane na segmenty, ustala porty źródłowe i docelowe.

##### 3. 🌍 **Internet Layer**
- Obsługuje adresację i trasowanie pakietów przez różne sieci.
- Dodaje nagłówki IP i wybiera trasę przez routery.

##### 4. 🔌 **Network Access Layer**
- Fizyczne przesyłanie danych – kable, Wi-Fi, MAC adresy.
- Tworzy ramki i przesyła je przez media transmisyjne.
