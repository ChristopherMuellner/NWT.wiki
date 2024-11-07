IPv4-Adressen sind in Klassen unterteilt, um Netzwerke zu organisieren und die Adressierung zu erleichtern. Es gibt fünf IPv4-Adressklassen, die sich durch den Bereich ihrer ersten Bits auszeichnen: A, B, C, D und E. Hier ist ein Überblick über die einzelnen Klassen:

### 1. **Klasse A**
   - **Bereich**: 0.0.0.0 bis 127.255.255.255
   - **Erstes Bit**: 0
   - **Standard-Subnetzmaske**: 255.0.0.0 (oder /8)
   - **Anzahl möglicher Hosts pro Netzwerk**: Ca. 16 Millionen (2³² - 2 Adressen pro Netzwerk)
   - **Verwendung**: Geeignet für sehr große Netzwerke (z. B. große Unternehmen oder Regierungsbehörden).
   - **Beispiel-Adresse**: 10.0.0.1

### 2. **Klasse B**
   - **Bereich**: 128.0.0.0 bis 191.255.255.255
   - **Erste beiden Bits**: 10
   - **Standard-Subnetzmaske**: 255.255.0.0 (oder /16)
   - **Anzahl möglicher Hosts pro Netzwerk**: Ca. 65.000
   - **Verwendung**: Mittelgroße Netzwerke (z. B. Universitäten oder mittlere Unternehmen).
   - **Beispiel-Adresse**: 172.16.0.1

### 3. **Klasse C**
   - **Bereich**: 192.0.0.0 bis 223.255.255.255
   - **Erste drei Bits**: 110
   - **Standard-Subnetzmaske**: 255.255.255.0 (oder /24)
   - **Anzahl möglicher Hosts pro Netzwerk**: 254
   - **Verwendung**: Kleinere Netzwerke (z. B. kleine Unternehmen oder Büros).
   - **Beispiel-Adresse**: 192.168.1.1

### 4. **Klasse D** (Multicast-Adressen)
   - **Bereich**: 224.0.0.0 bis 239.255.255.255
   - **Erste vier Bits**: 1110
   - **Verwendung**: Wird für Multicasting verwendet, d. h., eine Nachricht wird an eine bestimmte Gruppe von Empfängern gesendet. Dies ist häufig in Streaming- oder Konferenzanwendungen der Fall.
   - **Subnetzmaske**: Keine Standard-Subnetzmaske, da sie für Multicast verwendet wird.

### 5. **Klasse E** (Reserviert)
   - **Bereich**: 240.0.0.0 bis 255.255.255.255
   - **Erste vier Bits**: 1111
   - **Verwendung**: Für experimentelle Zwecke und für zukünftige Anforderungen reserviert. Nicht im regulären Netzwerkverkehr verwendet.

### Sonderfälle
Einige Adressbereiche sind für spezielle Zwecke reserviert:
- **Loopback-Adresse**: 127.0.0.0 bis 127.255.255.255 (häufig 127.0.0.1), verwendet für lokale Tests.
- **Private Adressen**: Bestimmte Adressbereiche in Klasse A, B und C sind privat und nicht im öffentlichen Internet routbar. Dazu gehören:
  - Klasse A: 10.0.0.0 bis 10.255.255.255
  - Klasse B: 172.16.0.0 bis 172.31.255.255
  - Klasse C: 192.168.0.0 bis 192.168.255.255

Die Klassen-basierte Einteilung ist heutzutage weniger relevant, da das **Classless Inter-Domain Routing (CIDR)** eingeführt wurde, welches flexiblere Subnetzmasken ermöglicht.