# R Twitter

[English](README.md) | [한국어](README.ko.md) | [日本語](README.ja.md)

Haiku에서 X(x.com)를 전용 창으로 여는 앱입니다.
[R Chromium](https://github.com/rainygirl/renkuos-rchromium-x86)을 브라우저 툴바 없이
띄우고, Qt는 필요 없습니다.

![Haiku의 R Twitter](docs/screenshot.png)

## pkgman으로 설치

32비트 x86 Haiku(x86_gcc2)에서:

```sh
pkgman add-repo https://pkgman.rainygirl.com/x86_gcc2
pkgman install rtwitter        # rchromium_x86(약 200 MB)도 함께 설치됩니다
```

설치 후 Deskbar -> Applications에서 **R Twitter**를 실행하십시오.

`pkgman add-repo`가 `Operation not supported`로 실패하면 그 이미지의 네트워크 킷에
TLS가 없는 것입니다. `http://pkgman.rainygirl.com/x86_gcc2`를 쓰십시오.

또는 명령 한 줄로 설치할 수도 있습니다. 아키텍처에 맞는 저장소를 알아서 고릅니다([설명](https://github.com/rainygirl/renkuos-rappmarket/blob/main/README.ko.md)):

```sh
curl -fsSL https://raw.githubusercontent.com/rainygirl/renkuos-rappmarket/main/install.sh | sh -s -- rtwitter
```

## 소스에서 설치

R Chromium이 먼저 설치되어 있어야 합니다. Haiku 기기에서:

```sh
make
make install        # 바탕화면과 Deskbar -> Applications에 R Twitter가 생깁니다
```

참고: 창을 닫으면 x.com 로그인이 유지되지 않습니다.

## AI 사용 고지

R Twitter의 일부는 AI 코딩 도구(Anthropic Claude)의 도움을 받아 개발했습니다.
모든 코드는 작성자가 검토하고 테스트했습니다.

## 라이선스

MIT. `assets/`의 Twitter 로고는 Apache 2.0입니다(`assets/NOTICE` 참고). Twitter와 새 로고는
해당 소유자의 상표입니다. 개발 기록은 [AGENTS.md](AGENTS.md)에 있습니다.
