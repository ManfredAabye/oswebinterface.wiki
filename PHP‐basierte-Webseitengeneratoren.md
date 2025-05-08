# PHP-basierte Webseitengeneratoren

Du suchst **PHP-basierte Webseitengeneratoren**, in die man relativ **einfach fremde PHP-Projekte wie das osWebinterface** integrieren kann – also Tools, die nicht rein statisch arbeiten, sondern auch **dynamische PHP-Seiten zulassen**.

Hier ist eine strukturierte Übersicht:

---

## ✅ **Geeignete PHP-Webseitensysteme für osWebinterface-Integration**

| System          | Art                   | Beschreibung & Eignung für osWebinterface                                                                                    |
| --------------- | --------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **Grav**        | Flat-File CMS         | ✔ Kein SQL nötig. PHP-basiert. Ermöglicht Integration von Fremd-PHP-Seiten über Custom Templates oder Plugins. Gut geeignet. |
| **ProcessWire** | CMS/CMF               | ✔ Flexibel. PHP-Modulstruktur. Ermöglicht leicht das Einbinden externer PHP-Skripte.                                         |
| **Kirby**       | Flat-File CMS         | ✔ Sehr sauberer Code. Unterstützt eigene PHP-Logik. Fremdseiten können per Controller oder Snippet eingebunden werden.       |
| **Spress**      | Static Site Generator | ✖ Für reine PHP-Seiten wie osWebinterface ungeeignet, da keine PHP-Ausführung im Frontend.                                   |
| **Sculpin**     | Static Site Generator | ✖ Ebenfalls nicht geeignet, da nur statisch – keine laufzeit-PHP möglich.                                                    |
| **Jigsaw**      | Static Site Generator | ✖ Basiert auf Laravel, aber nur zum Generieren – keine PHP-Ausführung auf der Zielseite.                                     |
| **Typo3**       | CMS                   | ✔ Sehr komplex, aber technisch möglich. Overkill für einfache Zwecke.                                                        |
| **WordPress**   | CMS                   | ✔ Sehr gut geeignet – osWebinterface kann per `iframe`, `page-template`, oder Plugin integriert werden.                      |
| **Joomla**      | CMS                   | ✔ Wie bei WordPress, Integration über Module oder `include` möglich.                                                         |
| **Contao**      | CMS                   | ✔ PHP-basiert, aber modular. Eher für erfahrene Nutzer geeignet.                                                             |

---

## 🔍 Empfehlung für einfache Integration von osWebinterface:

1. **Grav** – Leicht, flexibel, kein SQL notwendig. Sehr gut geeignet für Entwickler.
2. **WordPress** – Wenn du bereits Erfahrung damit hast. osWebinterface kann in eigene Templates oder per iFrame eingebettet werden.
3. **ProcessWire** – Sehr sauberer Aufbau, perfekte PHP-Kontrolle.
4. **Joomla** – Auch gut, wenn du dich damit auskennst.

---

## 🔧 Beispiel: Integration in **Grav**

* Lege das osWebinterface z. B. im Verzeichnis `/user/pages/oswebinterface/`
* Verwende eine benutzerdefinierte `template.html.twig`, die via PHP das Interface rendert:

  ```php
  <?php include_once 'relative/path/to/oswebinterface/index.php'; ?>
  ```

* Passe Routing und Zugriff ggf. über ein Grav-Plugin an

---

## Fazit

Wenn du das osWebinterface nativ (nicht nur als iFrame) integrieren willst, brauchst du **ein CMS oder Framework, das PHP-Dateien direkt ausführen kann**. Am besten geeignet dafür sind:

* **Grav**
* **WordPress**
* **ProcessWire**
* **Joomla**
