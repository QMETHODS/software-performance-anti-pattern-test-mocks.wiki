## Java Performance Antipattern Servlet

### Beschreibung
Beim Performance-Servlet handelt es sich um ein selbstentwickeltes Apache Tomcat Servlet, mit dem Zweck verschiedene Last-Szenarien zu erzeugen bzw. Micro-Benchmarks durchzuführen. Es werden diverse Beispiele angeboten, mit denen die im [QMETHODS Blog](https://www.qmethods.de/blog-java-performance-antipattern-code-rules.html) besprochenen Antipattern untersucht werden können.  
Für die Konfiguration stehen mehrere Optionen zur Verfügung. Ist das Warm-Up aktiviert, werden vor dem Start des eigentlichen Tests 20.000 Durchläufe ausgeführt, um die Java Virtual Machine (JVM) "aufzuwärmen". In diesem Zuge werden alle nötigen Klassen geladen und das Programm durch den Just-in-time-Compiler (JIT-Compiler) übersetzt und optimiert. Nach einem eventuellen Warm-Up aber vor dem eigentlichen Test kann eine Garbage Collection angefordert werden (welche von der JVM allerdings nicht zwingend durchgeführt wird). Außerdem kann in jedem Durchlauf eine Wartezeit von 1 ms erzwungen werden, wodurch das Speicherverhalten besser veranschaulicht werden kann.

### Installation und Deployment
Um das Servlet zu verwenden, muss ein [Apache Tomcat](http://tomcat.apache.org/) installiert sein. Dafür ist im Allgemeinen das Entpacken eines heruntergeladenen Archives ausreichend, sofern eine Java Installation bereits vorhanden ist. Das Servlet an sich ist in dem auf dieser Seite erhältlichen [antipattern.war](https://github.com/QMETHODS/java-performance-anti-pattern-servlet/blob/master/antipattern.war) enthalten. Diese Datei wird in das Tomcat Verzeichnis _webapps_ gelegt. Jetzt kann das Servlet benutzt werden.

Um das Servlet im Browser aufzurufen, wird bei einer lokalen Tomcat Installation mit dem Standard-Port folgende URL verwendet: _http://localhost:8080/antipattern/_. 

![Java Performance Anti-Pattern Servlet](https://www.qmethods.de/img/res/antipattern/antipattern-java-performance-servlet.png)

### Kurzbeschreibung der Antipattern
TODO
