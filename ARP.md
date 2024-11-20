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