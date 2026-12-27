# 맞춤법 검사용 자료 표

madi 맞춤법 검사기와 MadTeX Editor 의 한국어 맞춤법 검사에 들어가는 표입니다. 프로그램에 들어 있는 것과 같은 파일입니다.
국립국어원 사전에서 필요한 항목만 뽑아 만든 2차적 저작물이며, 뜻풀이와 용례는 들어 있지 않습니다.

| 파일 | 내용 | 출처 |
|---|---|---|
| `stdict_nouns.txt` | 체언·부사 표제어 | 국립국어원 표준국어대사전 (2026-06-05) |
| `stdict_verbs.txt` | 합성 용언 어간 | 국립국어원 표준국어대사전 (2026-06-05) |
| `stdict_irr.tsv` | 용언 어간의 활용 부류 | 국립국어원 표준국어대사전 (2026-06-05) |
| `urimal_verbs.txt` | 합성·파생 용언 어간 | 국립국어원 우리말샘 (2026-10-04) |
| `urimal_dialect.tsv` | 방언과 표준어 짝 | 국립국어원 우리말샘 (2026-10-04) |
| `urimal_norm.tsv` | 틀린 표기와 규범 표기 짝 | 국립국어원 우리말샘 (2026-10-04), 표준국어대사전 (2026-06-05) |

- 표준국어대사전: https://stdict.korean.go.kr · 우리말샘: https://opendict.korean.go.kr
- 파일은 UTF-8 이고, `#` 으로 시작하는 줄은 설명입니다.

## 라이선스

이 폴더의 표는 **CC BY-SA 2.0 KR**(크리에이티브 커먼즈 저작자표시-동일조건변경허락 2.0 대한민국)입니다. 이 조건에 따라 누구나 복제, 배포, 변경할 수 있습니다.
전문: [LICENSE-CC-BY-SA-2.0-KR.txt](LICENSE-CC-BY-SA-2.0-KR.txt), https://creativecommons.org/licenses/by-sa/2.0/kr/legalcode

출처 표시 예: madi 맞춤법 자료 표 (박희진, https://github.com/p14jeffwest/madi-release), 국립국어원 표준국어대사전·우리말샘 활용, CC BY-SA 2.0 KR.

## sha256

```
5169d4bc6a76d0aa331eadbc5850e7d3812c266943c162a361fb8c1876a21641  stdict_irr.tsv
2599a71b883f0a87a05baa71a9cf8857b029b938e9d4c95c35ecc450597e743e  stdict_nouns.txt
567c9f54b8eed6b945cc26a693d8a41950814a8976b0e5406ac5e89b6e4a4e27  stdict_verbs.txt
a7ff9be7431db5d993ae4bcbccb45baf15b2a5a7d3198af685f647061792aa28  urimal_dialect.tsv
f17e16cc4420606f2f818c2cea332f13c6d7109821339871c1319fe11304d826  urimal_norm.tsv
b4d18090998b7b9ab7d150b901f4c1d2c1a3bad4b43148734c6755e40591a22b  urimal_verbs.txt
```
