# VO4 시작하기

[English](Getting-Started) · [Español](es-Getting-Started) · [Tiếng Việt](vi-Getting-Started) · [Français](fr-Getting-Started) · [简体中文](zh-hans-Getting-Started) · [日本語](ja-Getting-Started) · [한국어](ko-Getting-Started) · [Русский](ru-Getting-Started) · [Deutsch](de-Getting-Started)

[VO4](https://github.com/ngotrungdao/vo4) · [전체 강좌(영어)](Tutorial)

## Windows에서 컴파일러 빌드하기

Python 3.8 이상을 설치하세요. Windows용 TinyCC 배포판을 저장소의 `tiny/`에 넣으세요. `tcc.exe`, `libtcc.dll`, `include/`, `lib/`, `COPYING`이 필요합니다. 저장소 루트에서 PowerShell을 열고 다음 명령을 실행하세요.

```powershell
python .\scripts\build.py
```

빌드가 끝나면 `vo4c.exe`와 C 컴파일러가 `dist/`에 생성됩니다. 두 구성 요소를 같은 위치에 유지하세요. [지원 플랫폼(영어)](https://github.com/ngotrungdao/vo4/blob/main/docs/implementation/platform-support.md)

## 도서관에서 책 빌리기

아래 프로그램을 저장소의 루트에 `hello-ko.vo4`라는 이름으로 저장하세요. 이 예제는 서울의 도서관에서 책 세 권을 14일 동안 빌리는 상황을 보여 줍니다. 파일 인코딩은 UTF-8로 설정하세요.

```vo4
void main() {
    string v_도서관 = "서울의 도서관";
    int64 v_책_수 = 3;
    int64 v_대출_일수 = 14;
    print(`도서관: ${v_도서관}`);
    print(`책 수: ${v_책_수} · 대출 일수: ${v_대출_일수}`);
}
```

### 컴파일하고 실행하기

```powershell
& .\dist\vo4c.exe .\hello-ko.vo4
if ($LASTEXITCODE -eq 0) { & .\hello-ko.exe }
```

### 예상 출력

```text
도서관: 서울의 도서관
책 수: 3 · 대출 일수: 14
```

프로그램은 `void main()`에서 시작합니다. 접두사 `v_`는 값을 담는 변수를 나타냅니다. 접두사 뒤의 이름에는 한글을 쓸 수 있습니다. 백틱으로 묶은 문자열에서는 `${...}` 자리에 값이 들어갑니다.

### 연습

책 수나 대출 기간을 바꾼 다음 다시 컴파일하고 두 줄의 출력을 확인하세요.
