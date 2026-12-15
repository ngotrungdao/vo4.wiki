# Premiers pas

[English](Getting-Started) · [Español](es-Getting-Started) · [Tiếng Việt](vi-Getting-Started) · [Français](fr-Getting-Started) · [简体中文](zh-hans-Getting-Started) · [日本語](ja-Getting-Started) · [한국어](ko-Getting-Started) · [Русский](ru-Getting-Started) · [Deutsch](de-Getting-Started)

[VO4](https://github.com/ngotrungdao/vo4) · [Cours complet (en anglais)](Tutorial)

## Compiler VO4 sous Windows

Installez Python 3.8 ou une version ultérieure. Placez la distribution Windows de TinyCC dans `tiny/` à la racine du dépôt. Ce dossier doit contenir `tcc.exe`, `libtcc.dll`, `include/`, `lib/` et `COPYING`. Dans PowerShell, exécutez la commande depuis la racine du dépôt.

```powershell
python .\scripts\build.py
```

La compilation place `vo4c.exe` et le compilateur C dans `dist/`. Conservez-les ensemble. [Plateformes prises en charge (en anglais)](https://github.com/ngotrungdao/vo4/blob/main/docs/implementation/platform-support.md)

## Emprunter des livres à la bibliothèque

Enregistrez ce programme sous `hello-fr.vo4` à la racine du dépôt. Dans cet exemple, une bibliothèque de Lyon prête trois livres pendant 14 jours. Utilisez l’encodage UTF-8.

```vo4
void main() {
    string v_bibliothèque = "Bibliothèque de Lyon";
    int64 v_nombre_de_livres = 3;
    int64 v_durée_du_prêt = 14;
    print(`Bibliothèque : ${v_bibliothèque}`);
    print(`Livres : ${v_nombre_de_livres} · Jours : ${v_durée_du_prêt}`);
}
```

### Compiler et exécuter

```powershell
& .\dist\vo4c.exe .\hello-fr.vo4
if ($LASTEXITCODE -eq 0) { & .\hello-fr.exe }
```

### Résultat attendu

```text
Bibliothèque : Bibliothèque de Lyon
Livres : 3 · Jours : 14
```

Le programme commence à `void main()`. Le préfixe `v_` indique une variable de valeur. Les noms peuvent contenir des lettres accentuées. Les accents graves délimitent une chaîne modèle et `${...}` y insère une valeur.

### Exercice

Modifiez le nombre de livres ou la durée du prêt, recompilez et vérifiez les deux lignes affichées.
