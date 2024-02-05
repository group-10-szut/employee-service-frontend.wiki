Was ich noch ändern würde ist...
1. in der employee-liste die einzelnen Employees in eine eigene Komponente auslagern.
2. das Hinzufügen von Qualifikationen erweitern, dass man mehrere auf Einmal auswählen kann.
3. (geht aus dem Punkt 2 hervor) Ausklappen von mehreren auf einmal Ermöglichen und diesen Bug mit zufälligen Bildern beseitigen
4. das Löschen von Qualifikationen soll so angepasst werden, dass vorher überprüft sein soll, ob es Mitarbeiter mit der Qualifikation gibt. Sonst kriegst du 500-er weil Backend leider CASCADE nicht unterstützt und keinen Default-Verhalten definiert hat, falls diese Verbindung zwischen Mitarbeiter und Qualifikation von einer der Seiten beendet wird (moin SQL constant failed).
5. CSS und Ansicht soll auch angepasst werden. Es sieht alles ein bissl verschoben aus.
6. generell Codeclean und Code dokumentieren. 
7. Qualifikation und Skill umbenennen, dass wir nur einen Namen haben.
8. Deutsche Wörter und Kommentare auf Englisch übersetzen.
9. Qualifikationen sollen auch eine zusätzliche Komponente bekommen.