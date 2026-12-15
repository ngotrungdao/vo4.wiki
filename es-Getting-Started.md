# Primeros pasos

[English](Getting-Started) · [Español](es-Getting-Started) · [Tiếng Việt](vi-Getting-Started) · [Français](fr-Getting-Started) · [简体中文](zh-hans-Getting-Started) · [日本語](ja-Getting-Started) · [한국어](ko-Getting-Started) · [Русский](ru-Getting-Started) · [Deutsch](de-Getting-Started)

[VO4](https://github.com/ngotrungdao/vo4) · [Curso completo (en inglés)](Tutorial)

## Preparar el compilador en Windows

Instala Python 3.8 o posterior. Dentro del repositorio, coloca la distribución de TinyCC para Windows en `tiny/`. Debe contener `tcc.exe`, `libtcc.dll`, `include/`, `lib/` y `COPYING`. Ejecuta este comando en PowerShell desde la raíz del repositorio.

```powershell
python .\scripts\build.py
```

El ejecutable `vo4c.exe` y el compilador de C quedan en `dist/`. Mantenlos juntos. [Plataformas compatibles (en inglés)](https://github.com/ngotrungdao/vo4/blob/main/docs/implementation/platform-support.md)

## Préstamo en la biblioteca

Guarda este programa como `hello-es.vo4` en la raíz del repositorio. En este ejemplo, una biblioteca de Bogotá presta tres libros durante 14 días. Usa la codificación UTF-8.

```vo4
void main() {
    string v_biblioteca = "Biblioteca de Bogotá";
    int64 v_número_de_libros = 3;
    int64 v_días_de_préstamo = 14;
    print(`Biblioteca: ${v_biblioteca}`);
    print(`Libros: ${v_número_de_libros} · Días: ${v_días_de_préstamo}`);
}
```

### Compilar y ejecutar

```powershell
& .\dist\vo4c.exe .\hello-es.vo4
if ($LASTEXITCODE -eq 0) { & .\hello-es.exe }
```

### Salida esperada

```text
Biblioteca: Biblioteca de Bogotá
Libros: 3 · Días: 14
```

El programa comienza en `void main()`. El prefijo `v_` indica que la variable contiene un valor. Puedes usar letras con tilde en los nombres. Las comillas invertidas delimitan una plantilla y `${...}` inserta un valor en el texto.

### Práctica

Cambia la cantidad de libros o los días de préstamo. Vuelve a compilar y comprueba las dos líneas.
