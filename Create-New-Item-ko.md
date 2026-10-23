# 새 아이템 만들기

[⌂ 홈](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [☰ 문서 색인](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-ko) · [🌐 언어](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>문서 색인</summary>

- [템플릿](#new_item_studio-1)
- [식별 정보](#new_item_studio-2)
- [모델 및 배치](#new_item_studio-3)
- [통계 및 가격](#new_item_studio-4)
- [효과 및 특전](#new_item_studio-5)
- [배포](#new_item_studio-6)
- [출력](#new_item_studio-7)
- [문제 해결](#new_item_studio-8)

</details>

<a id="new_item_studio"></a>

**새 아이템 만들기** 배송된 템플릿에서 별도의 장비 ID를 생성합니다.

1. **템플릿**: 내부 이름, 아이템 키, 장비 유형 또는 사용 가능한 게임 언어 이름을 검색합니다. 테이블에는 가능한 경우 영어 이름이 표시됩니다.
1. **식별 정보**: 할당된 ID를 유지하거나 수동을 선택합니다. 영어 이름이 필요합니다. 누락된 항목 언어 항목은 영어로 대체됩니다.
1. **모델 및 배치**: 템플릿을 유지하거나 glTF, GLB, OBJ, DAE, FBX 또는 ZIP를 가져옵니다. FBX에는 구성된 변환기가 필요합니다. 배치, 재료, 변형, 염료 및 아이콘을 검토합니다.
1. **통계 및 가격**: 원시 게임 값을 템플릿과 비교합니다. 고급 통계 편집은 아직 실험적입니다.
1. **효과 및 특전**: 시각 효과와 별도로 게임플레이 특전을 선택합니다. 4가지 특전이 기본 상한선입니다. 5~8개는 실험 모드가 필요합니다. 계획하기 전에 단계적 효과 배치를 적용하십시오.
1. **배포**: 상점, 제작법, 지원되는 보상 획득처 및 아이템 그룹을 검토합니다. 저장된 배포 경로는 최종 계획에 포함됩니다.
1. **출력**: 계획 만들기는 읽기 전용입니다. 모드 패키지를 내보내거나 오버레이 설치 내용을 검토하고 확인하세요. 새 아이템 만들기는 게임 원본 아카이브에 설치하지 않습니다.

유효한 템플릿 소켓은 유지됩니다. 방어구 웨이트 전송에는 호환되는 템플릿이나 검증된 몸체 제공자가 필요합니다. 템플릿 물리를 끄고 계획 만들기의 경고를 검토하세요. 각 메시 섹션은 65,535개 정점으로 제한됩니다. 가져온 모델의 염색은 기본적으로 꺼져 있습니다.

설치된 오버레이에서는 선택한 CDMW 설치만 제거하고 나머지는 유지합니다. 공유 파일 충돌과 제작법 의존성으로 인해 제거가 차단될 수 있습니다.

모드 병합은 호환되는 모드 폴더에서 별도의 DMM 패키지를 만듭니다. 충돌이 있으면 내보내기가 차단됩니다. 원본 패키지 대신 병합된 패키지를 사용하세요.

게임 업데이트에 대한 모드 확인은 기록된 원본과 현재 게임을 비교합니다. 별도의 업데이트된 DMM 패키지를 쓰기 전에 충돌을 검토하세요. 원본 모드와 게임 파일은 변경되지 않습니다.

효과는 대략적인 미리 보기이며 속성 피해를 추가하지 않습니다. 빌드나 게임 실행에 성공해도 저장된 게임에서의 장착 가능 여부, 외형, 능력치 또는 동작이 검증되는 것은 아닙니다.

<a id="new_item_studio-1"></a>

## 템플릿

같은 장비 계열의 템플릿으로 시작하세요. 첫 시험에서는 원래 모델을 유지하고 이름을 지정한 뒤 지원되는 상점 경로 하나를 선택해 별도 패키지를 만드세요. 이렇게 하면 가져온 기하, 재질이나 효과를 추가하기 전에 식별 정보와 배포 경로를 확인할 수 있습니다.

<a id="new_item_studio-2"></a>

## 식별 정보

플레이어에게 표시할 이름과 설명을 입력하세요. 자동 기술 식별자는 알려진 충돌을 피하며 Manual은 고급 선택입니다. 모드 폴더 이름을 바꾸면 패키지 메타데이터가 바뀌지만 아이템 식별 정보는 바뀌지 않습니다. 기존 독립 패키지를 업데이트할 때는 선택한 패키지의 식별 정보를 명시적으로 유지해야 합니다.

<a id="new_item_studio-3"></a>

## 모델 및 배치

참조하는 텍스처와 함께 모델을 가져오세요. FBX는 설정된 Blender 실행 파일을 사용합니다. 모든 부분과 변형을 확인하세요. 방어구에는 호환되는 스킨 가중치와 지원되는 템플릿 또는 제공 몸체가 필요합니다. 한 섹션은 정점 65,535개를 넘을 수 없습니다. 미리 보기가 작동하는 것만으로 내보내기 호환성이 입증되지는 않습니다.

이동, 회전, Scale은 미리 보기 조작 핸들을 선택합니다. 배치 숫자 필드로 정확한 값을 입력할 수 있으며 Uniform scale은 한 축을 바꿀 때 비율을 유지합니다. 기준 캐릭터, 크기와 부착 상태를 여러 각도에서 확인하세요. 계획 만들기 전에 Apply placement를 선택하고 가져온 모델이나 배치를 변경하면 다시 적용하세요.

외형은 선택한 모델 변형에 속합니다. 재질, 텍스처, 발광, 투명도, 아이콘을 각각 검토하세요. 가져온 모델의 염색은 처음에 비활성화되어 있습니다. 부드러운 투명도와 칠한 컷아웃은 서로 다른 셰이더 조건이 필요하며, 겹치는 투명 표면과 지원되지 않는 투과 표현은 게임에서 다르게 보일 수 있습니다. 계획의 재질 경고를 확인하세요.

<a id="new_item_studio-4"></a>

## 통계 및 가격

변경하기 전에 원시 값을 템플릿과 비교하세요. 가격과 강화 데이터는 외형과 별개입니다. 고급 능력치, 추가 레벨과 보너스는 실험적이며, 편집기가 숫자를 받아들였다고 해서 게임이 의도대로 해석한다는 뜻은 아닙니다.

등급, 필요 레벨 및 최대 내구도는 변경하기 전까지 템플릿에서 상속됩니다. 초기화하면 상속이 복원됩니다. 이는 게임의 원시 값이며, 알 수 없는 구조는 비활성화되고 게임 내 효과는 아직 검증되지 않았습니다. 명시적 변경은 .cditem v2를 사용하며 item.properties를 지원하는 리더가 필요합니다. 변경이 없는 레시피는 v1 호환성을 유지합니다.

<a id="new_item_studio-5"></a>

## 효과 및 특전

효과를 찾아보고 범주나 시간 동작으로 필터링한 뒤 선택한 효과를 배치된 미리 보기에서 확인하세요. 레이어, 이미터, 부착 위치를 검토하고 계획을 만들기 전에 대기 중인 변경을 적용하세요. 시각 효과와 게임플레이 특전은 별개입니다. 실험적인 상한을 의도적으로 시험하는 경우가 아니면 기본 특전 4개 제한을 유지하세요.

<a id="new_item_studio-6"></a>

## 배포

플레이어가 아이템을 얻는 방법으로 지원되는 상점, 제작법, 보상 또는 아이템 그룹을 선택하세요. 수량, 가격, 재료와 종속성을 확인하세요. 제작법과 보상 편집은 여전히 실험적입니다. 유효한 아이템 레코드가 있어도 획득 경로가 작동하지 않으면 일반 플레이에서 사용할 수 없을 수 있습니다.

<a id="new_item_studio-7"></a>

## 출력

계획 만들기 전에 관리자, 대상, 그리고 기반으로 사용할 기존 모드가 있다면 선택하세요. 예정된 추가 항목, 종속성, 경고와 차단 오류를 읽으세요. 이러한 입력을 바꾸면 계획이 무효화됩니다. Build plan은 읽기 전용이며, 폴더 내보내기, 패키지 기록, 오버레이 설치는 별개의 작업입니다.

> [!WARNING]
> Mod folder는 CDUMM, JMM과 빌드에 따라 DMM 출력을 지원하며 ZIP을 선택적으로 만들 수 있습니다. 업데이트된 관리자와 시험하기 위해 DMM을 다시 활성화했지만 새 아이템과 텍스처가 보존되는지는 게임 내 검증이 필요합니다. 이전 빌드는 이 경로를 비활성화합니다. 선택하기 전에 설치된 버전과 릴리스 노트를 확인하세요.

Add to existing mod는 선택한 패키지를 명시적으로 확장합니다. 포함 mounted items in a new mod는 설치된 오버레이의 지원 아이템을 별도 패키지로 복사합니다. 포함된 모든 아이템과 아카이브를 검토하고, 원본 패키지와 통합 패키지를 동시에 활성화하는 대신 생성된 교체 및 롤백 안내를 따르세요.

Independent item package는 게임 아카이브가 아닌 휴대용 .cditem 제작 패키지를 기록합니다. Mod Management에 추가하고 Apply changes를 검토한 뒤 문서화된 실험적 실행 방식을 사용하세요. 물리적 설치는 별도의 고급 작업입니다. 불명확한 소유권 충돌, 누락된 종속성과 지원되지 않는 모듈은 계속 차단됩니다.

<a id="new_item_studio-8"></a>

## 문제 해결

Build plan이 적용되지 않은 변경을 보고하면 모델 또는 효과 단계로 돌아가 적용하세요. 텍스처가 없으면 가져오기 종속성을 확인하고, 사용할 수 없는 출력은 선택한 관리자의 요구 사항을 읽으세요. 복구가 미리 보기 세션에 의존하지 않도록 원본 모델, 작업 파일, 내보낸 패키지와 설치 기록을 구분해 보관하세요.

### 참고자료

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hant)
