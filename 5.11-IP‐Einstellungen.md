1. **IP-Einstellungen für TCP/IP**:  
   Damit ein Rechner im Netzwerk kommunizieren kann, benötigt er:
   - Eine eindeutige IP-Adresse und Subnetzmaske
   - Die IP-Adresse des Routers (Gateway), um mit dem Internet verbunden zu sein
   - Die Adresse des DNS-Servers, um Internetadressen (Domainnamen) in IP-Adressen auflösen zu können


2. **Manuelle oder automatische IP-Einstellungen**:  
   IP-Adressen können manuell oder automatisch (z. B. über DHCP) zugewiesen werden, je nach Netzwerkkonfiguration.


3. **Befehl `ipconfig /all`**:
   - Zeigt die TCP/IP-Konfiguration bei Windows-Rechnern an. Für Unix/Linux-Systeme wird `ifconfig` oder `ip addr` verwendet.


4. **Verbindungstest mit `ping <ip-adresse>`**:
   - Dieser Befehl führt einen sogenannten „Connectivity-Test“ durch. Wird ein Internetname (z. B. google.de) anstelle einer IP-Adresse eingegeben, testet der Befehl auch die Namensauflösung über den DNS-Dienst.