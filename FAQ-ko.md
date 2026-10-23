# 자주 묻는 질문

[⌂ 홈](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [☰ 문서 색인](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-ko) · [🌐 언어](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="faq"></a>

**DDS 변환기를 설치해야 하나요?** 아니요. CDMW 번들 **cd-texture-dx.exe** 모든 DDS 미리 보기 및 재구축 워크플로에 사용합니다.

**모든 텍스처를 확대해야 합니까?** 아니요. 눈에 보이는 색상, UI 또는 발광 텍스처로 시작하세요. 법선, 패킹된 마스크, 벡터, 높이 맵 및 변위 맵은 일반적으로 가족을 알지 않는 한 보존 우선 상태로 유지되어야 합니다.

**텍스처 교체기는 언제 사용해야 하나요?** 일회성 편집된 PNG/DDS 교체에 사용하십시오. 느슨한 DDS 트리의 일괄 재구축 또는 일괄 업스케일을 위해 텍스처 워크플로를 사용하세요.

**무엇이 움직이는가요? 가장 안전한 첫 번째 백엔드는?** 사용 **사용 안 함** 먼저 경로 및 DDS 재구축 동작을 증명합니다. 그런 다음 직접 **Real-ESRGAN NCNN** 또는 알려진 양호한 **chaiNNer** 작은 하위 집합의 체인.

**출력 밝기나 세부 사항이 변경된 이유는 무엇입니까?** 업스케일 모델 및 수정 모드는 루마, 대비, 알파 또는 디테일을 변경할 수 있습니다. 원본과 비교하고, 다른 모델을 테스트하고, 공격적인 설정을 줄이거나, 눈에 보이는 텍스처에 대한 소스 일치 수정을 시도해 보세요.

**앱 패치가 직접 보관할 수 있습니까?** 지원되는 워크플로에만 해당됩니다. 일반적인 탐색, 미리보기 및 추출은 읽기 전용입니다. 패치 작업에는 명시적인 확인이 필요하며 구현된 경우 백업/복원 지원을 사용합니다.

**설정은 어디에 저장되나요?** 구성 파일과 캐시는 실행 파일 또는 로컬 소스 체크아웃 옆에 저장됩니다. 참조 [설정, 파일 및 종속성](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ko#profile_settings).

**검색에서 내 주제를 찾지 못하는 이유는 무엇입니까?** 기능 이름, 탭 이름, 파일 유형, 필드 레이블 또는 다음과 같은 증상을 시도해 보십시오. `기본 DDS`, `밝기`, `정상`, `아카이브`, `프로필`, 또는 `모드 지원`.

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/FAQ) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-zh-Hant)
