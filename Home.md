Website für VoIP: https://appear.in <br>
sciebo: https://th-koeln.sciebo.de/index.php/s/qHfLmDgkTKi6lWu <br>
Dokumentation: https://th-koeln.sciebo.de/index.php/s/PaBQdBXTDZUzpNp

***

Da ich selbst immer mal wieder nach schauen muss, welcher Ordner eigentlich wofür gedacht ist, hier schnell erreichbar als Wiki-Mainpage:

* **assets:** Hier könntet ihr später eure Assets (Models, Texturen, Szenenbeschreibungen etc.) ablegen. <br>
* **bin:** Hier kommen standardmäßig die fertigen, ausführbaren Programme hin. Das könnt ihr aber auch noch in der IDE ändern, falls ihr es anders haben wollt.<br>
* **build:** Nur als Vorschlag: Hier könntet ihr das Projekt „hinbuilden“, dann habt ihr alles in einem Ordner.<br>
* **framework:** Hier befinden sich .cpp und .h Dateien in denen die Funktionalität des Frameworks umgesetzt ist.
* **libs:** Hier befinden sich benötigte Bibliotheken.<br>
* **src:** Hier sollte später euer eigener Sourcecode liegen, damit alles richtig funktioniert. Neue Dateien, egal ob direkt in src oder in Unterordnern werden automatisch dem Projekt hinzugefügt, wenn ihr CMake ausführt.<br>
* **CMakeLists.txt:** Die Hauptprojektdatei. Aus dieser generiert CMake Projekte und Makefiles.<br>

***
