# Начало работы с VO4

[English](Getting-Started) · [Español](es-Getting-Started) · [Tiếng Việt](vi-Getting-Started) · [Français](fr-Getting-Started) · [简体中文](zh-hans-Getting-Started) · [日本語](ja-Getting-Started) · [한국어](ko-Getting-Started) · [Русский](ru-Getting-Started) · [Deutsch](de-Getting-Started)

[VO4](https://github.com/ngotrungdao/vo4) · [Полный курс (на английском)](Tutorial)

## Сборка компилятора в Windows

Установите Python 3.8 или новее. Поместите дистрибутив TinyCC для Windows в каталог `tiny/` в репозитории. В нём должны быть `tcc.exe`, `libtcc.dll`, `include/`, `lib/` и `COPYING`. Откройте PowerShell в корне репозитория и выполните команду.

```powershell
python .\scripts\build.py
```

После сборки `vo4c.exe` и компилятор C находятся в `dist/`. Храните их вместе. [Поддерживаемые платформы (на английском)](https://github.com/ngotrungdao/vo4/blob/main/docs/implementation/platform-support.md)

## Книги из библиотеки

Сохраните программу в кодировке UTF-8 в корне репозитория под именем `hello-ru.vo4`. В примере читатель берёт три книги на 14 дней в библиотеке Казани.

```vo4
void main() {
    string v_библиотека = "Библиотека Казани";
    int64 v_количество_книг = 3;
    int64 v_срок_выдачи = 14;
    print(`Библиотека: ${v_библиотека}`);
    print(`Книг: ${v_количество_книг} · Дней: ${v_срок_выдачи}`);
}
```

### Компиляция и запуск

```powershell
& .\dist\vo4c.exe .\hello-ru.vo4
if ($LASTEXITCODE -eq 0) { & .\hello-ru.exe }
```

### Ожидаемый вывод

```text
Библиотека: Библиотека Казани
Книг: 3 · Дней: 14
```

Программа начинается с `void main()`. Префикс `v_` обозначает переменную, которая хранит значение. В остальной части имени можно использовать кириллицу. Обратные кавычки ограничивают шаблон строки, а `${...}` подставляет в него значение.

### Упражнение

Измените количество книг или срок выдачи, затем заново скомпилируйте программу и проверьте обе строки.
