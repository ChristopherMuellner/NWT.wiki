<html>
<body>
<!--StartFragment--><html><head></head><body><h3><strong>TCP (Transmission Control Protocol)</strong></h3>
<p>TCP ist ein verbindungsorientiertes, zuverlässiges Transportprotokoll, das in der Netzwerkschicht des <strong>Internetprotokoll-Stacks</strong> arbeitet. Es wird häufig für Datenübertragungen im Internet verwendet, z. B. beim Abrufen von Webseiten oder Senden von E-Mails.</p>
<hr>
<h3><strong>Eigenschaften von TCP</strong></h3>
<ol>
<li>
<p><strong>Verbindungsorientiert:</strong><br>
TCP baut eine Verbindung zwischen Sender und Empfänger auf, bevor Daten übertragen werden (3-Wege-Handshake). Die Verbindung wird am Ende geordnet geschlossen.</p>
</li>
<li>
<p><strong>Zuverlässigkeit:</strong><br>
TCP sorgt dafür, dass Daten vollständig und in der richtigen Reihenfolge ankommen. Falls Datenpakete verloren gehen, werden sie erneut gesendet.</p>
</li>
<li>
<p><strong>Segmentierung:</strong><br>
Große Datenmengen werden in kleine Pakete (Segmente) aufgeteilt, die separat übertragen und am Ziel wieder zusammengesetzt werden.</p>
</li>
<li>
<p><strong>Flusskontrolle:</strong><br>
TCP passt die Datenrate an, um sicherzustellen, dass der Empfänger nicht überlastet wird.</p>
</li>
<li>
<p><strong>Fehlerkontrolle:</strong><br>
Jedes Paket enthält eine Prüfsumme. Fehlerhafte Pakete werden erkannt und erneut angefordert.</p>
</li>
<li>
<p><strong>Reihenfolgegarantie:</strong><br>
TCP stellt sicher, dass Pakete in der richtigen Reihenfolge geliefert werden, auch wenn sie über verschiedene Routen eintreffen.</p>
</li>
</ol>
<hr>
<h3><strong>Ablauf einer TCP-Verbindung</strong></h3>
<h4><strong>1. Verbindungsaufbau (3-Wege-Handshake):</strong></h4>
<ul>
<li><strong>SYN:</strong> Der Client sendet eine Synchronisierungsanfrage an den Server.</li>
<li><strong>SYN-ACK:</strong> Der Server bestätigt und sendet selbst eine Synchronisierungsanfrage.</li>
<li><strong>ACK:</strong> Der Client bestätigt die Anfrage. Die Verbindung ist jetzt aufgebaut.</li>
</ul>
<h4><strong>2. Datenübertragung:</strong></h4>
<ul>
<li>Daten werden in Segmente aufgeteilt und mit Sequenznummern versehen.</li>
<li>Der Empfänger sendet eine Bestätigung (ACK) für jedes korrekt empfangene Segment.</li>
<li>Nicht bestätigte Pakete werden erneut gesendet.</li>
</ul>
<h4><strong>3. Verbindungsabbau:</strong></h4>
<ul>
<li><strong>FIN/ACK:</strong> Beide Seiten signalisieren das Ende der Kommunikation mit FIN-Paketen, die jeweils bestätigt werden.</li>
</ul>
<hr>
<h3><strong>Beispiel: Abrufen einer Webseite mit TCP</strong></h3>
<ol>
<li>Der Browser (Client) stellt eine TCP-Verbindung zu einem Webserver her (z. B. auf Port 80 für HTTP).</li>
<li>Daten (z. B. die HTTP-Anfrage) werden zuverlässig übertragen.</li>
<li>Der Server antwortet mit der Webseite.</li>
<li>Nach der Übertragung wird die TCP-Verbindung geschlossen.</li>
</ol>
<hr>
<h3><strong>Vergleich: TCP vs. UDP</strong></h3>

Merkmal | TCP | UDP
-- | -- | --
Verbindung | Verbindungsorientiert | Verbindungslos
Zuverlässigkeit | Ja, mit Fehlerkorrektur | Nein
Geschwindigkeit | Langsamer (mehr Overhead) | Schneller
Verwendung | HTTP, FTP, E-Mail | DNS, VoIP, Video-Streaming


<hr>
<p><strong>Zusammenfassung:</strong><br>
TCP bietet zuverlässige, geordnete und fehlerfreie Datenübertragung und wird für Anwendungen verwendet, bei denen Datenintegrität wichtiger als Geschwindigkeit ist.</p></body></html><!--EndFragment-->
</body>
</html>


