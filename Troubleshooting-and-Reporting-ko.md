# 문제 해결 및 제한 사항

[⌂ 홈](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [☰ 문서 색인](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-ko) · [🌐 언어](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="troubleshooting"></a>

- **네이티브 DDS 도우미 누락**: DDS 미리보기 및 재구축 중지 명시적인 네이티브 백엔드 오류입니다. 확인하세요 `cd-texture-dx.exe` 앱 옆에 패키지되었습니다.
- **NCNN 모델 누락**: 직접 NCNN에는 유효한 실행 파일 및 일치가 필요합니다. `.param` / `.bin` 모델.
- **일치하는 PNG 출력이 없습니다**: 선택한 백엔드에서 사용 가능한 PNG 출력이 생성되지 않으면 DDS 재구축에서 변환할 항목이 없습니다.
- **잘못된 chaiNNer 경로**: 하드코딩된 체인 경로로 인해 체인이 잘못된 디렉터리에서 읽거나 잘못된 디렉터리에 쓸 수 있습니다.
- **밝기 또는 디테일 드리프트**: 출력을 신중하게 비교하고, 다른 모델을 테스트하거나 직접 NCNN 사후 수정을 변경합니다.
- **아카이브 미리보기 제한**: 특이한 DDS 레이아웃과 매우 큰 아카이브 스캔은 여전히 ​​최선의 경우입니다.
- **기술적 텍스처**: 우선 보존 처리는 노멀, 마스크, 패킹된 채널, 벡터 및 기타 정밀도에 민감한 맵에 대해 여전히 더 안전한 기본값입니다.

## Report a Problem

Report a Problem은 사이드바의 나를 지원하다 아래와 Help에 있습니다. 설치 버전, 정확한 작업, 재현 단계, 예상 결과와 실제 결과, 관련 게임 또는 관리자 설정을 적으세요. 보내기 전에 진단 초안과 스크린샷을 준비하고 검토하세요. 보고서는 별도의 비공개 수신함으로 전달되므로 증거 링크를 비공개로 보관하세요.

### 참고자료

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#privacy-and-support)
- [SECURITY.md](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hant)
