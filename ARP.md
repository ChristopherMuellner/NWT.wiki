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


Um den Ablauf zu verstehen und praktisch durchzuführen, lass uns Schritt für Schritt vorgehen. Ich erkläre dir die notwendigen Schritte und wir führen sie gemeinsam aus.

---

## **Schritt 1: Theoretisches Verständnis**
Bevor wir mit der Praxis starten, stelle sicher, dass du die grundlegenden Konzepte verstanden hast:
1. **Was ist ARP?**  
   Das Address Resolution Protocol (ARP) verbindet IP-Adressen mit MAC-Adressen. Wenn ein Gerät im Netzwerk kommunizieren möchte, benötigt es die MAC-Adresse des Zielgeräts, die durch ARP ermittelt wird.

2. **Wichtige Begriffe:**
   - **ARP Request:** Eine Anfrage an das Netzwerk, um die MAC-Adresse eines Geräts zu erhalten.
   - **ARP Reply:** Die Antwort mit der MAC-Adresse, wenn das Zielgerät die IP erkennt.
   - **ARP Cache:** Eine lokale Tabelle, in der bekannte Zuordnungen von IP- zu MAC-Adressen gespeichert sind.

---

## **Schritt 2: Praktischer Ablauf mit Wireshark**
Jetzt führen wir den beschriebenen Ablauf durch:

### **Ausrüstung:**
- Einen Computer mit Windows/Linux/macOS.
- Installiertes Wireshark (Kostenloses Tool zur Netzwerküberwachung).
- Eingabeaufforderung (CMD oder Terminal).

---

### **Ablauf Schritt für Schritt**
1. **ARP-Tabelle am Rechner auslesen (CMD):**
   - Öffne die Eingabeaufforderung (CMD).
   - Gib den Befehl ein:  
     ```
     arp -a
     ```
   - Dieser Befehl zeigt dir die ARP-Tabelle an, in der aktuelle Zuordnungen von IP- und MAC-Adressen gespeichert sind.

2. **ARP-Tabelle löschen (CMD):**
   - Lösche die ARP-Tabelle mit dem folgenden Befehl (Admin-Rechte erforderlich):  
     ```
     arp -d
     ```
   - Nun ist die Tabelle leer, und der Rechner wird bei der nächsten Anfrage ARP verwenden.

3. **Wireshark starten und ARP aufzeichnen:**
   - Starte Wireshark.
   - Wähle das aktive Netzwerkinterface (z. B. Ethernet oder WLAN).
   - Starte die Aufzeichnung durch Klicken auf den blauen "Shark"-Button.

4. **Ping-Befehl ausführen (CMD):**
   - Pinge eine Ziel-IP an, die du vorher nicht kontaktiert hast, z. B.:  
     ```
     ping 192.168.1.1
     ```
   - Dies löst eine ARP-Anfrage aus, da der Rechner die MAC-Adresse des Zielgeräts benötigt.

5. **Wireshark-Filter auf ARP setzen:**
   - Stoppe die Aufzeichnung.
   - Setze den Filter in Wireshark auf `arp`.
   - So kannst du gezielt die ARP-Pakete anzeigen.

6. **Analyse der Pakete (Wireshark):**
   - Schaue dir die ARP-Requests und ARP-Replies an:
     - **Request:** Siehst du eine Anfrage für die MAC-Adresse der Ziel-IP?
     - **Reply:** Antwortet das Zielgerät mit seiner MAC-Adresse?

---

## **Zusammenfassung und Hinweise**
- **CMD-Befehle:**
  - `arp -a`: Zeigt die ARP-Tabelle an.
  - `arp -d`: Löscht die ARP-Tabelle.
  - `ping [IP-Adresse]`: Löst ARP-Anfragen aus.

- **Wireshark:**
  - Filter: `arp`.
  - Beobachte, wie ARP-Adressen dynamisch aufgelöst werden.

Möchtest du mit einem der Schritte beginnen oder weitere Details zu einem spezifischen Punkt?


Um gezielt nach **ARP-Replies** zu filtern, kannst du in Wireshark einen spezifischeren Filter anwenden. Hier sind die Schritte:

---

### **Filter für ARP-Replies**
1. **Filter eingeben:**
   Gib im Filterfeld von Wireshark folgenden Filter ein:
   ```
   arp.opcode == 2
   ```
   - **`arp.opcode`** steht für den ARP-Operationstyp.
   - **`2`** bedeutet, dass es sich um ein ARP-Reply (Antwort) handelt.

2. **Enter drücken:**  
   Drücke **Enter**, um den Filter zu aktivieren. Jetzt werden dir nur noch ARP-Replies angezeigt.

---

### **Weitere wichtige Filter für ARP:**
- **Nur ARP-Requests:**  
   ```
   arp.opcode == 1
   ```
   - **`1`** steht für ARP-Requests (Anfragen).
  
- **Nach spezifischen IP-Adressen filtern:**  
   Möchtest du z. B. nur ARP-Pakete sehen, die sich auf eine bestimmte IP beziehen (z. B. `192.168.178.20`), verwende:  
   ```
   arp.dst.proto_ipv4 == 192.168.178.20
   ```

- **Filter für Antworten von einer bestimmten Quelle:**  
   Um nur ARP-Replies von einer bestimmten IP-Adresse (z. B. `192.168.178.1`) zu sehen, nutze:  
   ```
   arp.src.proto_ipv4 == 192.168.178.1
   ```

---

### **Praxisbeispiel:**
Setze zuerst den allgemeinen Filter `arp.opcode == 2`, um alle ARP-Replies zu sehen. Wenn du den Absender oder Empfänger weiter eingrenzen willst, kombiniere die Filter, z. B.:
```
arp.opcode == 2 and arp.src.proto_ipv4 == 192.168.178.1
```

---

**Möchtest du diese Filter ausprobieren und prüfen, ob du ARP-Replies in deinem Wireshark-Log findest?**
