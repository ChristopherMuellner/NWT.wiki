**ARP (Address Resolution Protocol)** ist ein Netzwerkprotokoll, das die Zuordnung zwischen einer **IP-Adresse** (logische Adresse) und einer **MAC-Adresse** (physische Adresse) ermöglicht. Es wird in IPv4-Netzwerken eingesetzt, um Geräte innerhalb desselben Netzwerks zu erreichen.

### **Funktionsweise**
1. **ARP-Request**: Ein Gerät sendet eine Broadcast-Anfrage ins Netzwerk: *"Wer hat IP-Adresse X? Sag es mir (MAC-Adresse Y)"*.
2. **ARP-Reply**: Das Zielgerät mit der passenden IP-Adresse antwortet direkt mit seiner MAC-Adresse.

### **Einsatzbereich**
- Wird benötigt, um Datenpakete auf der **Data Link Layer (Layer 2)** von OSI weiterzuleiten.
- Typisch bei lokalen Netzwerken wie Ethernet.

### **Besonderheiten**
- **Caching**: Ergebnisse werden im ARP-Cache gespeichert, um wiederholte Anfragen zu minimieren.
- **ARP-Spoofing**: Ein Sicherheitsrisiko, bei dem ein Angreifer falsche MAC-Adressen vortäuscht.

Kurz: **ARP** verbindet IP- und MAC-Adressen, um Geräte in lokalen Netzwerken zu identifizieren.

# Laut Buch:

### Zusammenfassung: ARP-Ablauf und Datenpaket-Übertragung im Internet

#### **Theoretische Grundlagen**
1. **ARP-Funktion**: Das Address Resolution Protocol (ARP) verknüpft IP-Adressen mit MAC-Adressen und speichert diese Zuordnung in einem Cache.
2. **Adressauflösung**:
   - **Im selben Subnetz**:
     - Der ARP-Cache wird überprüft, ob die Ziel-IP bereits einer MAC-Adresse zugeordnet ist.
     - Falls kein Eintrag vorhanden ist, wird eine ARP-Anfrage (Broadcast) an alle Hosts gesendet.
     - Der Host mit der passenden IP antwortet per ARP-Reply (Unicast) und teilt seine MAC-Adresse mit.
     - Beide Seiten speichern die Zuordnung im Cache.
   - **In einem anderen Subnetz**:
     - Der Absender nutzt das Standard-Gateway (Router) zur Weiterleitung.
     - Das Gateway löst ebenfalls MAC-Adressen auf und leitet das Datenpaket weiter.
3. **Weiterleitung durch das Gateway**:
   - Überprüfung des IP-Headers, um Routing-Informationen zu erhalten.
   - Nutzung des ARP-Protokolls, um entweder die MAC-Adresse des Zielhosts oder eines weiteren Gateways zu ermitteln.
   - Dieser Vorgang wiederholt sich, bis das Ziel erreicht ist oder das TTL-Feld (Time to Live) abläuft.

#### **Praktische Aufgabenstellung**
- **Analyse mit Wireshark**:
  - Netzwerkverkehr eines Rechners aufzeichnen.
  - Fokus auf ARP-Protokollaktivitäten legen, um den Ablauf der Adressauflösung nachzuvollziehen.



# Übung mit ARP
