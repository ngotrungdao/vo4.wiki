# VO4 入门

[English](Getting-Started) · [Español](es-Getting-Started) · [Tiếng Việt](vi-Getting-Started) · [Français](fr-Getting-Started) · [简体中文](zh-hans-Getting-Started) · [日本語](ja-Getting-Started) · [한국어](ko-Getting-Started) · [Русский](ru-Getting-Started) · [Deutsch](de-Getting-Started)

[VO4](https://github.com/ngotrungdao/vo4) · [完整教程（英语）](Tutorial)

## 在 Windows 上构建编译器

安装 Python 3.8 或更新版本。将 Windows 版 TinyCC 放入仓库中的 `tiny/` 目录。该目录应包含 `tcc.exe`、`libtcc.dll`、`include/`、`lib/` 和 `COPYING`。在仓库根目录打开 PowerShell，运行以下命令。

```powershell
python .\scripts\build.py
```

构建后，`vo4c.exe` 和 C 编译后端位于 `dist/`，请将它们保留在一起。 [平台支持（英语）](https://github.com/ngotrungdao/vo4/blob/main/docs/implementation/platform-support.md)

## 在图书馆借书

将下面的程序以 UTF-8 编码保存到仓库根目录，文件名为 `hello-zh-hans.vo4`。这个例子记录了在杭州的图书馆借三本书、借期 14 天的情况。

```vo4
void main() {
    string v_图书馆 = "杭州图书馆";
    int64 v_图书数量 = 3;
    int64 v_借阅天数 = 14;
    print(`图书馆：${v_图书馆}`);
    print(`图书数量：${v_图书数量} · 借阅天数：${v_借阅天数}`);
}
```

### 编译并运行

```powershell
& .\dist\vo4c.exe .\hello-zh-hans.vo4
if ($LASTEXITCODE -eq 0) { & .\hello-zh-hans.exe }
```

### 预期输出

```text
图书馆：杭州图书馆
图书数量：3 · 借阅天数：14
```

程序从 `void main()` 开始执行。`v_` 前缀表示值变量，后面的名称可以使用汉字。反引号包围字符串模板，`${...}` 把表达式的值插入文本。

### 练习

修改借书数量或借期，重新编译并检查两行输出。
