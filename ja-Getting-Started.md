# VO4 入門

[English](Getting-Started) · [Español](es-Getting-Started) · [Tiếng Việt](vi-Getting-Started) · [Français](fr-Getting-Started) · [简体中文](zh-hans-Getting-Started) · [日本語](ja-Getting-Started) · [한국어](ko-Getting-Started) · [Русский](ru-Getting-Started) · [Deutsch](de-Getting-Started)

[VO4](https://github.com/ngotrungdao/vo4) · [全チュートリアル（英語）](Tutorial)

## Windows でコンパイラをビルドする

Python 3.8 以降をインストールします。Windows 版 TinyCC をリポジトリ内の `tiny/` に配置します。必要なファイルとディレクトリは `tcc.exe`、`libtcc.dll`、`include/`、`lib/`、`COPYING` です。リポジトリのルートで PowerShell を開き、次のコマンドを実行します。

```powershell
python .\scripts\build.py
```

ビルドすると `vo4c.exe` と C コンパイラが `dist/` に生成されます。両方を同じ場所に置いてください。 [対応プラットフォーム（英語）](https://github.com/ngotrungdao/vo4/blob/main/docs/implementation/platform-support.md)

## 図書館で本を借りる

次のプログラムを UTF-8 で、リポジトリのルートに `hello-ja.vo4` として保存します。この例では、横浜の図書館で本を3冊、14日間借ります。

```vo4
void main() {
    string v_図書館 = "横浜の図書館";
    int64 v_本の冊数 = 3;
    int64 v_貸出日数 = 14;
    print(`図書館: ${v_図書館}`);
    print(`本の冊数: ${v_本の冊数} · 貸出日数: ${v_貸出日数}`);
}
```

### コンパイルして実行する

```powershell
& .\dist\vo4c.exe .\hello-ja.vo4
if ($LASTEXITCODE -eq 0) { & .\hello-ja.exe }
```

### 実行結果

```text
図書館: 横浜の図書館
本の冊数: 3 · 貸出日数: 14
```

プログラムは `void main()` から始まります。接頭辞 `v_` は値を保持する変数を示します。その後ろの名前には日本語を使えます。バッククォートで囲んだ文字列では、`${...}` の位置に値が入ります。

### 練習

冊数か貸出日数を変更し、再コンパイルして2行の出力を確認してください。
