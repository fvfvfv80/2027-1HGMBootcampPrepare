# 5주차 분량 — 3D 캐릭터 모델 및 애니메이션 에셋 활용

> 문서 상태: PROPOSED · 멘토 논의용\
> 교육 구분: 자율 이수\
> 난이도: 중 (제안)\
> 예상 학습 및 실습 시간: 사전 실습 후 산정

## 1. 강의 요약

[멘토 상세 강의 초안](../../02_Learning_Materials/Self_Paced/Week05/Mixamo_Character_Animation.md)을 바탕으로 외부에서 확보하거나 아트 파트에서 전달받은 캐릭터 모델과 애니메이션을 Unity에 적용한다.

## 2. 학습목표

- 외부 FBX를 가져오고 Humanoid Rig와 Avatar를 설정할 수 있다.
- 서로 다른 캐릭터에서 같은 애니메이션을 재생할 수 있다.
- Pivot, Root Bone, Root Motion의 역할을 설명하고 캐릭터의 게임 내 기준점과 시각 모델을 분리할 수 있다.

## 3. 해당 강의가 필요한 이유

프로젝트에 전달된 모델을 곧바로 사용할 수 있도록 가져오기 설정, 애니메이션 연결, 위치 보정에 필요한 기본 점검 방법을 익힌다.

## 4. 실제 교육 내용 요약

- Mixamo에서 모델과 애니메이션 확보, FBX Import 설정 및 에셋 관리
- Humanoid와 Generic의 적용 범위, Avatar와 Bone Mapping, 애니메이션 리타기팅
- Animator 및 Animator Controller 연결, CharacterRoot와 CharacterVisual 분리
- Pivot과 Root Bone, 지면 기준 보정, Root Motion과 코드 기반 이동의 역할
- 자동 위치 보정은 상세 초안의 심화 실습 후보로 둔다.

## 5. 교육자료 제작 형식

- 문서: FBX 확보부터 Unity 설정과 점검까지를 담은 상세 강의 초안
- 예제: 두 캐릭터로 공통 클립을 재생하는 테스트 씬
- 영상 및 퀴즈: 설정·재생 시연 영상 후보, Avatar와 기준점 확인 문제

## 6. 사례 비교

캐릭터마다 다른 Pivot을 게임 이동 기준으로 사용하는 경우와 공통 CharacterRoot 아래 시각 모델의 위치를 보정하는 경우를 비교한다. Avatar 설정과 Root Motion 용어는 Unity 공식 매뉴얼을 참고한다. [Humanoid 리타기팅](https://docs.unity3d.com/6000.0/Documentation/Manual/Retargeting.html) · [Root Motion](https://docs.unity3d.com/6000.0/Documentation/Manual/RootMotion.html)

## 7. 확인 문제 구성

- 애니메이션이 다른 캐릭터에서 재생되지 않을 때 어떤 Avatar 설정을 점검하는가?
- 모델이 떠 보일 때 게임 내 기준점과 모델 위치 중 어디를 확인하는가?

## 8. 실습 및 과제 후보

별도 소규모 프로젝트 또는 테스트 씬에 두 캐릭터를 등록하고, 같은 애니메이션을 재생한다. 두 모델의 지면 기준을 맞추고 Avatar 설정, 재생 결과, 보정 내용을 기록한다.

## 9. 과제 통과 기준 후보 3줄

1. 두 캐릭터에 유효한 Humanoid Avatar가 설정되어 있다.
2. 두 캐릭터에서 같은 클립이 재생되는 것을 씬에서 확인할 수 있다.
3. 두 캐릭터의 게임 내 기준점과 시각 모델이 분리되어 있으며 지정한 확인 자세에서 지면 기준이 맞는다.

## 10. 핵심 요약

Avatar로 리타기팅에 필요한 대응 관계를 설정하고 게임 내 기준점과 모델의 시각적 위치를 구분한다.

## 11. HGM_Workspace 운영 기능

마크다운 본문과 퀴즈를 사용한다. 시연 영상, 실습 씬 링크나 실행 결과 제출을 운영할 경우 지원 범위를 확인한다.

## 12. 논의 필요 사항

- 사용할 Unity 버전과 모델별 Import 및 보정 절차를 테스트 씬에서 검증
- 외부 모델·애니메이션·이미지의 출처 및 교육용 이용 범위 확인
- Animator Controller와 Blend Tree의 상세 범위, 자동 보정의 선택 실습 여부
