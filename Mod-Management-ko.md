# 모드 관리

[⌂ 홈](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [☰ 문서 색인](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-ko) · [🌐 언어](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>문서 색인</summary>

- [모드 관리](#mod_management)
- [Retrofit/Repackage](#mod_package_retrofit)
- [모드 패키징 및 출력](#mod_packaging)

</details>

<a id="mod_management"></a>

## 모드 관리

열기 **유틸리티 > 모드 관리** 먼저 아이템을 생성하거나 새 아이템 생성 아카이브를 읽지 않고

- **개요** 는 설치 상태, 누락된 아카이브 폴더, 바로가기를 표시합니다. **설치된 모드** 는 모델 미리보기와 함께 CDMW 설치 목록을 표시합니다. **독립 아이템** 는 실험적인 .cditem 패키지를 설치합니다.
- **다시 패키징** 는 모드 폴더나 ZIP을 지원되는 관리자가 사용할 형식으로 변환하고 같은 페이지에 결과를 표시합니다.
- **모드 통합** 호환 가능한 모드 폴더를 별도의 패키지로 결합합니다. **게임 업데이트에 따른 모드 확인** 기록된 소스 데이터를 현재 게임과 비교합니다.
- **복구** 는 다시 빌드, 다시 적용, 새로 시작 기능을 제공하며, 원본 아카이브 변경 사항을 오버레이로 옮기기 전에 검토합니다.
- 제거 및 복구는 검토 및 확인이 필요하며, 기존 백업과 롤백 워크플로우를 보존합니다. 미리보기는 게임 아카이브에 기록하지 않습니다.

<a id="mod_package_retrofit"></a>

## Retrofit/Repackage

열기 **유틸리티 > 모드 관리 > 다시 패키징** 에서 기존 모드 폴더나 ZIP을 검사하고 지원되는 관리자가 사용할 형식으로 변환하세요.

- 기존 모드를 열고, 감지된 파일과 메타데이터를 검토한 후, 원하는 대상 레이아웃을 선택합니다.
- 배포된 게임 아카이브를 변경하는 대신 재패키징된 결과를 별도의 출력으로 작성합니다.
- 설치 전에 생성된 관리자 메타데이터 및 폴더 보고서를 사용하여 결과를 검토하십시오.

<a id="mod_packaging"></a>

## 모드 패키징 및 출력

앱은 일반 워크플로 출력과 모드 지원 패키징을 별도로 유지하므로 결과를 모드 관리자에 배치하기 전에 검토할 수 있습니다.

- **출력 루트** 텍스처 작업 흐름에 대한 일반 DDS 결과 폴더입니다.
- **Mod-ready 내보내기** 다음을 사용하여 패키지 접두어가 붙은 느슨한 트리를 작성합니다. `manifest.json` 해당 내보내기 모드가 활성화되면 선택적 관리자 메타데이터도 확인하세요.
- **대상 모드 관리자**: 패키지를 만드는 도구가 지원하는 프로필을 선택하세요. 메시, 텍스처, 새 아이템 패키지는 구조와 호환성 제한이 서로 다릅니다. 생성된 폴더 구조와 설명 파일을 유지하고, 다른 작업 방식의 메타데이터 규칙을 가져오지 마세요.
- **텍스처 교체기** 편집된 파일과 일치하는 원본에서 시작하기 때문에 일반적으로 일회성 모드 지원 텍스처 출력을 위한 가장 깨끗한 경로입니다.
- **아카이브 브라우저** 패치 워크플로는 구현된 경우 백업/복원 지원을 통해 명시적이고 확인된 작업입니다. 이는 일반적인 탐색의 일부가 아닙니다.

권장 방법: 리뷰 폴더에 빌드하고 비교 또는 외부 뷰어에서 검사한 다음 모드 관리자를 모드 준비가 완료된 최종 폴더로 복사하거나 지정하세요.

### 참고자료

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hant)
