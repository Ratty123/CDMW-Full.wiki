# 메시 편집기

[⌂ 홈](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [☰ 문서 색인](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-ko) · [🌐 언어](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>문서 색인</summary>

- [메시 열기 및 편집](#mesh_editor-1)
- [부품](#mesh_editor-2)
- [교체 모델 가져오기](#mesh_editor-3)
- [머티리얼 실험](#mesh_editor-4)
- [정점 매개변수](#mesh_editor-5)
- [제작된 천 프로필](#mesh_editor-6)
- [헤어 도구 (실험적 기능)](#mesh_editor-7)
- [장비 및 가중치](#mesh_editor-8)
- [모프 및 맞춤 조정](#mesh_editor-9)
- [편집 메시 완료](#mesh_editor-10)
- [초안](#mesh_editor-11)
- [메시 파일 내보내기](#mesh_editor-12)
- [빌드 모드](#mesh_editor-13)

</details>

<a id="mesh_editor"></a>

**메시 편집기** 내장된 Rust/D3D12 편집기에서 지원되는 아카이브 또는 로컬 메시를 엽니다. 누락되었거나 호환되지 않는 도우미는 편집을 차단하고 재시도를 제공합니다.

<a id="mesh_editor-1"></a>

## 메시 열기 및 편집

- 지원되는 PAC, PAM 또는 PAMLOD에 대해 메시 편집기에서 열기를 선택합니다. 가져온 형상은 사용 가능한 Free Edit 경로를 사용합니다.
- 활성화된 선택, 변환, 브러시, 토폴로지, 정리, 노멀, UV, 레이어 및 Morph & Refit을 사용하세요. 비활성화된 각 컨트롤은 제한 사항을 설명합니다.
- Exact Game Asset는 보호된 소스 레코드를 보존합니다. Free Edit는 새로 검증된 출력에 대해 지원되는 형상 변경을 허용합니다.
- 편집 및 실행 취소/다시 실행은 Finish Edit Mesh가 결과를 검증하고 게시할 때까지 격리된 세션에 유지됩니다. 변경된 개정판을 내보내기 전에 유효성 검사를 다시 실행하십시오.

편집 없이 탐색하려면 Orbit을 사용하세요. 오른쪽 버튼 드래그로 회전하고 가운데 버튼 드래그로 이동하며 휠로 확대·축소합니다. Fit은 전체 메시를, Frame Selected는 선택 영역을 화면에 맞춥니다. Solid (Textured)에는 확인된 머티리얼이 필요합니다. Solid + Wire, X-Ray, Normals, Bounds, Bones는 검사용 보기를 제공합니다.

<a id="mesh_editor-2"></a>

## 부품

View는 뷰포트에서만 기하를 숨기며 Mod 또는 Include는 출력 포함 여부를 제어합니다. Output Preview로 준비된 결과를 확인하세요. Mesh islands는 한 부분 안의 연결되지 않은 조각을 다룹니다. 지원되지 않는 하위 LOD 매핑은 사라질 삼각형을 추측하지 않고 제외를 차단합니다.

<a id="mesh_editor-3"></a>

## 교체 모델 가져오기

Import Replacement...로 아카이브 메시 전체 또는 선택한 파트를 교체하세요. 가져온 각 파트의 대상을 지정한 뒤 원본 재질 또는 가져온 재질과 텍스처를 선택하세요.

가져온 모델은 디코딩된 크기와 위치를 유지합니다. Fit to Original은 선택 사항이며 Reset Placement는 가져올 때의 배치를 복원합니다. Mod는 출력 포함 여부를 제어하며 뷰포트 숨김과는 독립적입니다.

중립 외형 메시에는 실험적 기능 경고가 표시되며, 추가 활성화 버튼 없이 가져오기와 모드 포함을 사용할 수 있습니다. 게임에서 위치, 배율 또는 애니메이션이 잘못될 수 있습니다. 가져온 모델의 배치는 유지되며, 내보낼 때 전달된 스킨 가중치로 중립 표시 변환을 역변환합니다. 잘못된 지오메트리와 누락된 종속 파일은 계속 출력을 차단합니다.

Output Preview에서 준비된 결과를 확인합니다. 편집을 마치고 검증한 다음 Build Mod로 필요한 동반 파일을 포함하세요. 초안은 지오메트리, 포함된 파트, 재질 및 배치를 보존합니다.

지원되는 PAC, PAM 또는 PAMLOD 하나를 한 번에 교체할 수 있습니다. 활성 Morph & Refit 연결을 먼저 해제하세요. 지원되지 않는 구조나 누락된 종속 파일이 있으면 Apply가 차단됩니다.

<a id="mesh_editor-4"></a>

## 머티리얼 실험

부분을 선택한 뒤 Inspector의 개별 제목에서 발광, Translucency 또는 Shader experiments를 펼치세요. 재질을 편집할 때 Parts를 접어 둘 수 있습니다. Mesh islands는 부품 안에서 처음에 접혀 있습니다. 지원되는 선택은 캡처된 원본 셰이더와 재질 종속성에 따라 달라집니다. Apply는 편집을 준비하고 Restore와 Undo/Redo는 이전 설정을 복구합니다. 마친 뒤 검증하고 Build Mod로 재질 동반 파일을 포함하세요.

머티리얼 래퍼를 공유하는 파트에는 같은 설정이 필요합니다. 다른 실험을 선택하기 전에 호환되지 않는 재정의를 복원하세요. 미리 보기는 게임 셰이더를 근사하므로 굴절, 조명 및 애니메이션이 게임과 다를 수 있습니다.

<a id="mesh_editor-5"></a>

## 정점 매개변수

메시 데이터 > 정점 매개변수를 열고 정점, 모서리, 면 또는 파트를 선택하세요. 위치, UV 좌표, 노멀, 스킨 가중치를 확인하고 지원되는 변경 값을 입력한 다음 적용을 선택하면 일괄 변경이 하나의 실행 취소 단계로 커밋됩니다. 버리기는 대기 중인 입력을 지웁니다.

편집 가능 여부는 형식, LOD, 원본 매핑 및 출력 지원에 따라 달라집니다. 지원되지 않는 채널은 읽기 전용이며, 일괄 편집이 거부되면 어떤 정점도 변경되지 않습니다. UV1과 정점 색상은 편집할 수 없습니다. 스킨 가중치를 편집하려면 지원되는 Exact PAC LOD0 레이아웃과 확인된 본 팔레트가 필요합니다. 별도의 Rig & Weights 도구는 계속 숨겨져 있습니다.

<a id="mesh_editor-6"></a>

## 제작된 천 프로필

메시 데이터 > 천 > 제작된 천 프로필을 열고 확보된 변형을 선택하세요. 미리 보기에 프로필 사용은 지원되는 시작 값을 불러옵니다. 미리 보기 슬라이더는 모드를 변경하지 않습니다.

모드용 프로필 편집에서 공유 할당 그룹과 원본 프로필을 선택한 다음 재정의할 원시 값을 선택하세요. 프로필 편집 적용과 프로필 할당 복원은 실행 취소/다시 실행을 지원합니다. 마침과 모드 빌드는 복제된 프로필, 목록 및 사이드카 할당을 포함합니다. PAC 단일 파일 내보내기에는 이러한 동반 파일을 담을 수 없습니다.

게임에서 활성화되는 변형은 추정하지 않습니다. 프로필 편집은 천 가이드나 본 바인딩을 만들지 않으며, 미리 보기 움직임으로 게임 내 동작이 입증되지는 않습니다.

<a id="mesh_editor-7"></a>

## 헤어 도구 (실험적 기능)

Kliff, Damiane, Oongka용 헤어 도구는 실험적 기능입니다. 만들기는 빈 피팅용 두피에서 시작하고, 편집은 기존 헤어스타일을 불러옵니다. 머리카락과 움직임은 게임 내에서 테스트되지 않았으므로 제대로 작동하지 않을 수 있습니다.

Draw는 Freehand, Straight, Arc, Circle을 제공합니다. Stroke smoothing, Bend, Follow scalp, Move reach로 모양을 조절하세요. Ctrl을 누르면 일시적으로 두피에서 떨어져 그릴 수 있으며 충돌 감지는 계속 유지됩니다.

<a id="mesh_editor-8"></a>

## 장비 및 가중치

Rig & Weights는 도구 레일에서 일시적으로 숨겨져 있습니다. 구현은 유지됩니다.

<a id="mesh_editor-9"></a>

## 모프 및 맞춤 조정

기존 아이템은 Modify Original에서 시작하세요. 기준 몸체를 불러오거나 지정하고, 의상을 불러온 뒤 해당 부분을 선택해 바인딩하세요. 소매 끝, 겨드랑이, 벨트와 얇은 장식의 맞춤 상태를 확인하세요. Reset은 미리 보기를 버리고 Bake는 결과를 유지합니다. Refit은 스켈레톤이나 애니메이션이 아니라 기하를 변경합니다.

Fit to body는 바인딩된 모든 의상을 Surface 모드, 강도 100%, 최소 여유 간격 0.1%로 미리 봅니다. 체형 슬라이더는 필요하지 않습니다. Reset은 미리 보기를 버리고 Bake는 유지합니다.

대규모 피팅과 체형 슬라이더 변경에는 최대 90초가 걸릴 수 있습니다. Bake 전에 소매 끝, 겨드랑이, 벨트와 얇은 장식을 확인하세요. 복잡한 주름은 여전히 수동 조정이 필요할 수 있습니다. 다시 피팅하기 전에 잘못된 Bake를 실행 취소하거나 원본 메시를 다시 불러오세요.

맞춤과 부분 제거를 함께 할 때는 맞춤, 확인, 베이크, 편집 메시 완료, Start next edit pass 순서가 안정적입니다. 다음 편집 단계에서 불필요한 부분을 제외하고 모드를 만드세요. 지원되지 않는 토폴로지는 다시 열어도 지원되지 않습니다. 몸체와 의상 출력은 각각의 원래 아카이브 경로를 유지합니다.

<a id="mesh_editor-10"></a>

## 편집 메시 완료

> [!IMPORTANT]
> Finish는 검증된 한 리비전을 CDMW에 반영합니다. 모드 폴더를 쓰거나 오버레이를 설치하지 않으며, 복구 가능한 초안이 저장되었음을 보장하지도 않습니다. 다른 편집으로 리비전이 바뀌기 전까지 Build Mod는 이 검증을 재사용할 수 있습니다. Free Edit는 전용 패키지 내보내기 경로를 사용합니다.

Resume current edit는 원본을 기준으로 반영된 작업 세션을 계속합니다. Start next edit pass는 반영된 게임 데이터를 새 기준으로 다시 빌드합니다. Add to Archive Browser는 현재 앱 세션용 Edited results를 준비합니다. 이 항목은 CDMW를 재시작하면 남지 않습니다.

<a id="mesh_editor-11"></a>

## 초안

초안 복구에는 연결된 프로젝트와 일치하는 원본 데이터가 필요합니다. 프로젝트 설명 파일, 작업 영역 매니페스트와 저장된 세대를 함께 보관하세요. 원본이 다르면 복구가 거부됩니다. 이전 세대를 복구했다고 해서 최신 편집이나 내보낸 패키지까지 복구된 것은 아닙니다.

<a id="mesh_editor-12"></a>

## 메시 파일 내보내기

외부에서 편집하려면 내보낸 GLB, FBX 또는 OBJ를 CDMW 동반 파일과 함께 보관하세요. 정확히 다시 가져오려면 정점과 조인트 식별 정보가 안정적이어야 하며 토폴로지를 변경하는 모디파이어는 이를 무효화할 수 있습니다. Blender에서 GLB의 _CDMW_VERTEX_ID 속성 또는 FBX의 CDMW_VERTEX_ID UV 레이어를 유지하고 필요한 메시와 아마추어를 내보내며 모든 본 영향을 포함하세요. 형식별 설정은 편집 가능 교환 가이드를 따르세요.

<a id="mesh_editor-13"></a>

## 빌드 모드

Build Mod에는 필요한 생성된 동반 파일이 포함됩니다. 이 파일을 함께 내보낼 수 없으면 단일 메시 파일 내보내기가 제공되지 않을 수 있습니다. 기존 출력 폴더와 ZIP은 덮어쓰지 않습니다. 결과가 불확실하면 새 대상으로 재시도하기 전에 완성된 출력을 확인하세요.

내보내기를 검증하려면 실제 완성된 출력을 종속성과 함께 다시 열고 알고 있는 편집을 비교하세요. 원본 아카이브 항목을 열거나 실행 중인 편집기를 재개해도 내보낸 바이트를 다시 읽는 것은 아닙니다. 미리 보기 외형과 패키지 검증은 게임 내 시험과 별개입니다.

- 메시 파일 내보내기는 별도의 재구성된 자산을 작성합니다. Build Mod는 느슨한 관리자 패키지 또는 DMM 아카이브 그룹 패키지를 작성합니다.
- 오버레이로 설치하려면 검토, 확인, 게임 종료 및 복구 확인이 필요합니다. 마지막 오버레이 복원 설치는 저장된 영수증을 사용합니다.

텍스처 편집에는 텍스처 작업 공간을 사용하세요. 머리카락 외형에도 전용 DDS 편집 연결 기능이 있습니다. 새 장비 아이템을 만들려면 새 아이템 만들기를, 장비 배치에는 Placement & Animations를 사용하세요.

Mesh Editor는 선택한 인터페이스 언어를 따릅니다. 도구 사용 가능 여부는 여전히 원본 형식, 선택한 LOD와 출력 경로에 따라 달라집니다.

### 참고자료

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hant)
