# Erste Schritte mit VO4

[English](Getting-Started) · [Español](es-Getting-Started) · [Tiếng Việt](vi-Getting-Started) · [Français](fr-Getting-Started) · [简体中文](zh-hans-Getting-Started) · [日本語](ja-Getting-Started) · [한국어](ko-Getting-Started) · [Русский](ru-Getting-Started) · [Deutsch](de-Getting-Started)

[VO4](https://github.com/ngotrungdao/vo4) · [Vollständiger Kurs (Englisch)](Tutorial)

## Den Compiler unter Windows bauen

Installieren Sie Python 3.8 oder neuer. Legen Sie die Windows-Version von TinyCC im Verzeichnis `tiny/` des Repositories ab. Es muss `tcc.exe`, `libtcc.dll`, `include/`, `lib/` und `COPYING` enthalten. Führen Sie den folgenden Befehl in PowerShell im Stammverzeichnis des Repositories aus.

```powershell
python .\scripts\build.py
```

Der Build legt `vo4c.exe` und den C-Compiler unter `dist/` ab. Lassen Sie beide am selben Ort. [Unterstützte Plattformen (Englisch)](https://github.com/ngotrungdao/vo4/blob/main/docs/implementation/platform-support.md)

## Bücher aus der Stadtbücherei

Speichern Sie das Programm als UTF-8-Datei `hello-de.vo4` im Stammverzeichnis des Repositories. In diesem Beispiel werden in Köln drei Bücher für 14 Tage ausgeliehen.

```vo4
void main() {
    string v_bücherei = "Stadtbücherei Köln";
    int64 v_anzahl_bücher = 3;
    int64 v_leihdauer = 14;
    print(`Bücherei: ${v_bücherei}`);
    print(`Bücher: ${v_anzahl_bücher} · Tage: ${v_leihdauer}`);
}
```

### Kompilieren und ausführen

```powershell
& .\dist\vo4c.exe .\hello-de.vo4
if ($LASTEXITCODE -eq 0) { & .\hello-de.exe }
```

### Erwartete Ausgabe

```text
Bücherei: Stadtbücherei Köln
Bücher: 3 · Tage: 14
```

Das Programm beginnt in `void main()`. Das Präfix `v_` kennzeichnet eine Variable, die einen Wert enthält. Der übrige Name darf Umlaute enthalten. Backticks umschließen eine Vorlage, und `${...}` setzt einen Wert in den Text ein.

### Übung

Ändern Sie die Anzahl der Bücher oder die Leihdauer. Kompilieren Sie das Programm erneut und prüfen Sie beide Ausgabezeilen.
