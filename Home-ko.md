# Crimson Desert Mod Workbench · 문서

[⌂ 홈](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [☰ 문서 색인](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-ko) · [🌐 언어](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)

[⬇ 다운로드](https://github.com/Ratty123/CDMW-Full/releases) · [소스](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

## 시작하기

[첫 실행 체크리스트](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-ko) · [새 아이템 만들기](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ko) · [메시 편집기](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ko)

<a id="overview"></a>

## 개요

| 면적 | 도구 |
| --- | --- |
| 자산 | [새 아이템 만들기](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ko#new_item_studio), [아카이브 브라우저](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ko#archive_browser), [모델 라이브러리](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-ko#model_library), 그리고 [아이콘 생성기](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-ko#icon_creator) |
| 제작 | [메시 편집기](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ko#mesh_editor), [배치 및 애니메이션](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-ko#placement_studio), 그리고 [텍스처](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ko#workflow_overview) |
| 유틸리티 | [모드 관리](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ko#mod_management) (포함: [다시 패키징](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ko#mod_package_retrofit)), [형식 탐색기](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-ko#format_explorer), [번역](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-ko#translation_studio), [연구](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-ko#research), 그리고 [텍스트 검색](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-ko#text_search) |

처음 실행할 때는 다음을 따르세요. [첫 실행 체크리스트](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-ko#first_run_checklist). 컴팩트 작업 공간은 최초 실행 레이아웃입니다. 저장된 컴팩트 또는 클래식 선택이 우선합니다.

> [!NOTE]
> 문서는 설명하는 소스 빌드를 기준으로 합니다. 공개 릴리스와 개발 빌드는 다를 수 있습니다. 조작이나 출력 옵션이 설치된 버전과 다르면 릴리스 노트를 확인하세요.

<a id="safety"></a>

## 안전 모델

많은 DDS 파일이 일반 사진이 아닌 데이터 텍스처이기 때문에 이 앱은 보수적입니다. 흐릿하고, 밋밋하고, 시끄러워 보이거나 채널이 꽉 찬 텍스처는 노멀, 마스크, 벡터, 높이 또는 재질 응답 데이터를 전달할 수 있습니다.

- **텍스처 정책** 자동 규칙은 위험한 기술 맵을 일반적인 눈에 띄지 않게 유지하려고 합니다. PNG/업스케일 처리.
- **플래너 프로필** 그리고 **플래너 경로** 파일 계열을 알고 있는 경우 이러한 가정을 변경하기 위한 고급 컨트롤입니다.
- **미리보기 정책** 파일별 실행 전 보기입니다. 대규모 실행 전에 사용하세요.
- **드라이런** 작은 폴더 필터를 사용하면 전체 출력 단계를 실행하지 않고도 계획을 검증하는 데 유용합니다.
- 아카이브 패치에는 명시적인 작업이 필요하며 지원되는 경우 백업을 사용합니다. 추출 및 미리보기는 읽기 전용입니다.

파일이 무엇인지 확실하지 않은 경우 공격적인 워크플로를 할당하기 전에 연구에서 파일을 분류하거나 검사하세요. 프로필.

## 문서 색인

- [첫 실행 체크리스트](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-ko)
- [문서 색인](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-ko)
- [아카이브 브라우저](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ko)
- [새 아이템 만들기](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ko)
- [메시 편집기](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ko)
- [텍스처](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ko)
- [배치 및 애니메이션](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-ko)
- [모델 라이브러리](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-ko)
- [아이콘 생성기](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-ko)
- [모드 관리](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ko)
- [독립 아이템](https://github.com/Ratty123/CDMW-Full/wiki/Independent-Item-Packages-ko)
- [번역 / 텍스트 검색](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-ko)
- [형식 탐색기 / 연구](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-ko)
- [프로필 및 설정](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ko)
- [문제 해결 및 제한 사항](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ko)
- [자주 묻는 질문](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ko)
- [기여](https://github.com/Ratty123/CDMW-Full/wiki/Contributing-ko)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)
