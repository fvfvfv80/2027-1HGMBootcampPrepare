# **Unity 개발자를 위한 3D 캐릭터 리깅 및 애니메이션 활용 가이드**

> 문서 상태: DRAFT · 5주차 분량 상세 강의 초안
>
> 배포 전 실습 Unity 버전에서 Avatar 설정, Root Motion 및 위치 보정 절차를 확인한다. 외부 에셋과 이미지의 출처 및 교육용 이용 범위를 확인한다.
>
> [5주차 교육자료 형식안](../../../01_Education_Proposal/Self_Paced/Week05_3D_Asset_Integration.md)

이 문서는 Unity 개발자가 3D 캐릭터 에셋을 가져와 리깅 구조를 이해하고, 서로 다른 캐릭터의 애니메이션을 재사용하며, 캐릭터마다 다른 Pivot으로 발생하는 위치 문제를 해결할 수 있도록 안내하는 실무 가이드입니다.

특히 프로그래머가 3D 모델링이나 애니메이션 제작에 대한 전문 지식이 없어도 기본적인 캐릭터 애니메이션 시스템을 구축할 수 있도록 설명하는 것을 목표로 합니다.

## **전체 학습 목표**

- Mixamo에서 캐릭터와 애니메이션 에셋을 찾고 다운로드할 수 있다.
- Unity에서 Humanoid Rig를 설정할 수 있다.
- 서로 다른 캐릭터의 본 구조에 애니메이션을 적용할 수 있다.
- 캐릭터별 Pivot과 Root 차이로 발생하는 위치 문제를 이해하고 해결할 수 있다.
- 여러 캐릭터에 공통 애니메이션을 재사용할 수 있다.

## **목차**

1. 에셋 찾기 (Mixamo)
2. 모델 다운로드
3. 모델에 다른 모델의 애니메이션 적용하기
4. Pivot 통일 및 바닥 위치 보정

# **1. 에셋 찾기 (Mixamo)**

## **1-1. Mixamo란?**

**Adobe Mixamo**

[Mixamo 공식 사이트](https://www.mixamo.com/)

3D 캐릭터 및 애니메이션 에셋 제공 서비스

Mixamo는 Adobe에서 제공하는 3D 캐릭터 자동 리깅 및 애니메이션 서비스입니다.

Unity 개발자에게 유용한 이유는 다음과 같습니다.

- 별도의 모델링 작업 없이 캐릭터를 확보할 수 있습니다.
- 자동 리깅 기능을 제공합니다.
- 걷기, 뛰기, 점프, 공격 등 다양한 애니메이션을 제공합니다.
- 동일한 캐릭터에 여러 애니메이션을 적용할 수 있습니다.
- Humanoid 기반 애니메이션 재사용이 가능합니다.

10

## **1-2. 캐릭터 에셋 찾기**

1. Mixamo 사이트에 접속합니다.
2. Adobe 계정으로 로그인합니다.
3. Characters 메뉴를 선택합니다.
4. 원하는 캐릭터를 선택합니다.
5. 캐릭터의 기본 자세와 형태를 확인합니다.

처음 학습할 때는 사람 형태의 기본 캐릭터를 사용하는 것을 권장합니다.

사람 형태의 캐릭터는 Unity의 Humanoid 시스템을 이용하기 쉽기 때문입니다.

## **1-3. 애니메이션 에셋 찾기**

Animations 메뉴에서 원하는 동작을 검색합니다.

| 애니메이션    | 용도  |
| -------- | --- |
| Idle     | 대기  |
| Walking  | 걷기  |
| Running  | 달리기 |
| Jumping  | 점프  |
| Punching | 공격  |
| Death    | 사망  |

**실무 팁**

처음부터 다양한 애니메이션을 다운로드하지 말고 Idle, Walk, Run 세 가지를 먼저 확보하는 것이 좋습니다.

이 세 가지를 이용하면 Unity Animator Controller와 Blend Tree의 기본 개념을 학습할 수 있습니다.

# **2. 모델 다운로드**

## **2-1. 캐릭터 모델 다운로드**

캐릭터를 선택한 후 Download 버튼을 누릅니다.


추천 다운로드 설정입니다.

| 항목                 | 설정         |
| ------------------ | ---------- |
| Format             | FBX Binary |
| Pose               | T-Pose     |
| Skin               | With Skin  |
| Frames Per Second  | 30         |
| Keyframe Reduction | None       |

여기서 가장 중요한 옵션은 Skin입니다.

- **With Skin**: 캐릭터 메시, 본, 스킨 웨이트가 포함됩니다.
- **Without Skin**: 캐릭터 메시 없이 애니메이션 및 본 데이터가 포함됩니다.

캐릭터 모델을 처음 다운로드할 때는 With Skin을 사용합니다.

## **2-2. 애니메이션 다운로드**

원하는 애니메이션을 선택한 후 Download합니다.


추천 설정입니다.

| 항목                 | 설정           |
| ------------------ | ------------ |
| Format             | FBX Binary   |
| Skin               | Without Skin |
| Frames Per Second  | 30           |
| Keyframe Reduction | None         |

애니메이션을 Without Skin으로 다운로드하면 캐릭터 메시가 중복으로 포함되지 않으므로 파일 관리가 편리합니다.

## **2-3. Unity 프로젝트 폴더 구성**

다음과 같은 폴더 구성을 권장합니다.

```
Assets/
│
├── Characters/
│   ├── Character_A/
│   │   └── Character_A.fbx
│   │
│   └── Character_B/
│       └── Character_B.fbx
│
├── Animations/
│   ├── Idle.fbx
│   ├── Walk.fbx
│   ├── Run.fbx
│   └── Jump.fbx
│
├── Materials/
│
├── Animator/
│   └── CharacterAnimator.controller
│
└── Prefabs/
```

캐릭터 모델과 애니메이션 파일을 분리해서 관리하는 것이 중요합니다.

# **3. 모델에 다른 모델의 애니메이션 적용하기**

Unity의 가장 유용한 기능 중 하나는 **서로 다른 3D 캐릭터의 본 구조를 Unity Humanoid Avatar로 변환하여 동일한 애니메이션을 재사용할 수 있다는 것**입니다.

예를 들어 다음과 같은 상황을 생각해 보겠습니다.


- 캐릭터 A: Mixamo 기본 인간 캐릭터
- 캐릭터 B: 다른 사이트에서 다운로드한 인간 캐릭터
- 애니메이션: 캐릭터 A에서 다운로드한 Walk 애니메이션

목표는 캐릭터 A의 Walk 애니메이션을 캐릭터 B에서도 사용하는 것입니다.

## **3-1. 본(Bone)이 다르면 애니메이션을 사용할 수 없는가?**

결론부터 말하면 **본의 이름이나 개수가 다르더라도 Humanoid 규격에 맞게 매핑할 수 있다면 애니메이션을 재사용할 수 있습니다.**

3D 캐릭터마다 다음과 같은 차이가 있을 수 있습니다.

| 항목    | 캐릭터 A         | 캐릭터 B        |
| ----- | ------------- | ------------ |
| 본 이름  | Hips          | Pelvis       |
| 척추 본  | Spine, Spine1 | Spine, Chest |
| 팔 본   | LeftArm       | UpperArm_L   |
| 다리 본  | LeftUpLeg     | Thigh_L      |
| 기본 자세 | T-Pose        | A-Pose       |
| 골반 위치 | 상대적으로 높음      | 상대적으로 낮음     |

이런 차이를 Unity의 Humanoid Avatar가 중간에서 처리합니다.

Unity는 각 캐릭터의 실제 본을 공통적인 Humanoid 구조에 대응시킵니다.

```
캐릭터 A                  캐릭터 B
   Hips                     Pelvis
     │                         │
   Spine                     Spine
     │                         │
   Chest                     Chest
     │                         │
   LeftArm                  UpperArm_L
     │                         │
   LeftHand                 Hand_L
```

즉, 실제 본 이름이 달라도 Unity가 동일한 신체 부위로 인식하도록 설정하면 됩니다.

### **본이 다를 때 발생할 수 있는 문제**

| 문제             | 발생 원인                     | 해결 방법                 |
| -------------- | ------------------------- | --------------------- |
| 팔이 이상하게 회전     | 본 방향 및 기본 자세 차이           | T-Pose 보정             |
| 다리가 비정상적으로 움직임 | Avatar 매핑 오류              | Configure에서 본 매핑 확인   |
| 손목이나 발목이 어색함   | 본 위치와 비율 차이               | Avatar 및 Muscle 설정 조정 |
| 애니메이션이 실행되지 않음 | 필수 본 누락                   | Humanoid 필수 본 확인      |
| 캐릭터가 공중에 뜸     | Root Transform 및 기준 높이 차이 | Root 및 Feet 보정        |

**중요:** Humanoid는 사람의 주요 관절을 추상화하는 시스템입니다. 모든 본을 똑같이 복사하는 기능은 아닙니다. 손가락, 보조 본, 꼬리 등의 추가 본은 별도 처리해야 할 수 있습니다.

또한 Generic Rig는 Humanoid처럼 서로 다른 임의의 본 구조를 자동으로 대응시키지 않습니다. Generic 애니메이션은 일반적으로 동일한 본 계층과 Root Node를 사용하는 것이 중요합니다.



## **3-2. 캐릭터 A의 Avatar 설정**

Unity Project 창에서 캐릭터 A의 FBX를 선택합니다.

Inspector에서 다음과 같이 설정합니다.


| 항목                | 설정                     |
| ----------------- | ---------------------- |
| Animation Type    | Humanoid               |
| Avatar Definition | Create From This Model |

Apply를 클릭합니다.

이제 캐릭터 A의 본 구조를 기준으로 Avatar가 생성됩니다.

## **3-3. 캐릭터 B의 Avatar 설정**

캐릭터 B의 FBX도 동일한 방식으로 설정합니다.

| 항목                | 설정                     |
| ----------------- | ---------------------- |
| Animation Type    | Humanoid               |
| Avatar Definition | Create From This Model |

Apply를 클릭합니다.

그 후 Configure를 눌러 본 매핑을 확인합니다.


다음 사항을 확인합니다.

- Hips가 골반에 정확히 연결되었는가?
- Spine과 Chest가 올바르게 연결되었는가?
- 양쪽 팔과 다리가 정확하게 매핑되었는가?
- 손과 발의 방향이 정상인가?
- 캐릭터가 올바른 T-Pose를 유지하는가?

문제가 있다면 수동으로 본을 지정하거나 Pose 메뉴에서 Enforce T-Pose를 실행합니다.

## **3-4. 애니메이션 FBX 설정**

이제 캐릭터 A에서 다운로드한 Walk 애니메이션 FBX를 선택합니다.


다음과 같이 설정합니다.

| 항목                | 설정                     |
| ----------------- | ---------------------- |
| Animation Type    | Humanoid               |
| Avatar Definition | Copy From Other Avatar |
| Source            | Character A Avatar     |

여기서 Source는 애니메이션을 제공한 캐릭터 A의 Avatar입니다.

이렇게 하면 애니메이션 FBX의 본 구조를 A의 Avatar에 대응시켜 가져올 수 있습니다.

## **3-5. 캐릭터 B에 애니메이션 적용하기**

마지막으로 캐릭터 B에 Animator를 추가합니다.

```
Character_B
│
├── Animator
│   ├── Controller
│   │    └── CharacterAnimator
│   │
│   └── Avatar
│        └── Character_B Avatar
│
└── Armature
     └── Mesh
```

Animator의 Avatar에는 반드시 캐릭터 B의 Avatar를 연결합니다.

Animator Controller에는 앞서 가져온 Walk 애니메이션을 등록합니다.


이제 캐릭터 A에서 가져온 애니메이션을 캐릭터 B에서 사용할 수 있습니다.

핵심 정리

애니메이션 FBX의 Source Avatar와 실제 애니메이션을 재생할 캐릭터의 Avatar는 다를 수 있습니다.

- 애니메이션 FBX: 원본 캐릭터 A의 Avatar
- 실제 게임 캐릭터: 대상 캐릭터 B의 Avatar

Unity가 이 두 Avatar를 이용해 애니메이션을 리타게팅합니다.

# **4. Pivot 통일 및 바닥 위치 보정**

서로 다른 캐릭터에 애니메이션을 적용할 때 가장 자주 발생하는 문제 중 하나가 캐릭터의 위치가 달라지는 현상입니다.

대표적인 증상은 다음과 같습니다.

- 캐릭터가 애니메이션 실행 중 공중에 뜹니다.
- 발이 바닥 아래로 들어갑니다.
- Idle에서는 정상인데 Walk에서 위치가 달라집니다.
- 캐릭터마다 이동하거나 회전하는 기준점이 다릅니다.
- 같은 애니메이션인데 캐릭터마다 지면과의 거리가 다릅니다.

이 문제를 해결하려면 Pivot, Root Bone, Root Motion을 구분해서 이해해야 합니다.

## **4-1. Pivot이란?**

Pivot은 오브젝트의 위치와 회전을 계산하는 기준점입니다.


캐릭터마다 Pivot이 서로 다른 위치에 있을 수 있습니다.

**캐릭터 A**

골반에 Pivot이 위치

**캐릭터 B**

발뒤꿈치에 Pivot이 위치

이런 차이가 있으면 동일한 위치에 캐릭터를 배치하더라도 실제 발의 위치가 달라질 수 있습니다.

따라서 여러 캐릭터를 동일한 시스템에서 사용한다면 공통된 기준점을 정하는 것이 좋습니다.

## **4-2. Pivot, Root Bone, Root Motion의 차이**

이 세 가지는 서로 다른 개념입니다.

| 구분          | 역할                      |
| ----------- | ----------------------- |
| Pivot       | 3D 오브젝트의 위치와 회전 기준점     |
| Root Bone   | 캐릭터 본 계층의 최상위 기준 본      |
| Root Motion | 애니메이션에 기록된 캐릭터의 이동 및 회전 |

예를 들어 캐릭터의 Pivot은 발바닥에 있지만 Root Bone은 골반에 있을 수 있습니다.

이것은 잘못된 구조가 아닙니다.

권장 구조는 다음과 같습니다.


```
CharacterRoot
│
├── CharacterVisual
│   │
│   ├── Animator
│   │
│   ├── Armature
│   │   └── Hips
│   │       ├── Spine
│   │       ├── LeftLeg
│   │       └── RightLeg
│   │
│   └── SkinnedMeshRenderer
│
└── CharacterController
```

여기서 CharacterRoot는 게임 내 캐릭터의 이동 기준점으로 사용합니다.

CharacterVisual은 실제 모델을 배치하고 위치를 보정하는 역할을 담당합니다.

따라서 모델의 원점이 골반이든 발뒤꿈치든 CharacterVisual의 Local Position을 조정하여 동일한 지면 기준으로 맞출 수 있습니다.

## **4-3. Unity에서 Pivot 위치 통일하기**

가장 간단하고 실용적인 방법은 부모 오브젝트를 만드는 것입니다.

### **작업 순서**

1. Hierarchy에서 Create Empty를 실행합니다.
2. 이름을 `CharacterRoot`로 지정합니다.
3. Position을 `(0, 0, 0)`으로 설정합니다.
4. 기존 캐릭터 모델을 CharacterRoot의 자식으로 이동합니다.
5. 자식 모델의 Local Position을 조정합니다.
6. Scene에서 발바닥이 지면에 정확하게 닿는지 확인합니다.

예를 들어 다음과 같습니다.

| 항목                | 캐릭터 A | 캐릭터 B |
| ----------------- | ----- | ----- |
| CharacterRoot Y   | 0     | 0     |
| CharacterVisual Y | 0     | 0.25  |
| 발바닥 월드 Y          | 0     | 0     |

캐릭터 B의 발바닥이 원래 0.25m 아래에 위치했다면 Visual을 0.25m 올려서 보정합니다.

이 방식의 장점은 다음과 같습니다.

- 원본 FBX를 수정하지 않아도 됩니다.
- 캐릭터마다 다른 Pivot을 보정할 수 있습니다.
- 애니메이션 파일을 수정하지 않아도 됩니다.
- 게임 내 이동 기준점을 통일할 수 있습니다.

단, 모델의 위치 보정과 Root Motion의 수직 이동 보정은 별개의 작업이므로 함께 확인해야 합니다.

## **4-4. Root Transform Position (Y) 설정하기**

이제 가장 중요한 부분입니다.

Unity는 애니메이션의 Root Transform을 이용하여 캐릭터의 위치를 계산합니다.

특히 Humanoid 애니메이션에서는 Root Transform Position (Y)의 설정에 따라 캐릭터가 지면에서 뜨거나 내려가는 현상이 발생할 수 있습니다.

### **설정 위치**

1. Project 창에서 애니메이션 FBX를 선택합니다.
2. Inspector에서 Animation 탭을 선택합니다.
3. Clips 항목에서 수정할 애니메이션을 선택합니다.
4. Root Transform Position (Y) 항목을 찾습니다.

### **일반적인 Idle 및 Walk 애니메이션**

| 항목             | 설정   |
| -------------- | ---- |
| Bake Into Pose | 체크   |
| Based Upon     | Feet |
| Offset         | 0    |

이렇게 설정하면 수직 Root 이동을 게임 오브젝트의 이동으로 사용하지 않고 애니메이션 포즈에 포함시킵니다.

### **Jump 애니메이션**

점프처럼 실제로 캐릭터가 위아래로 이동해야 하는 애니메이션은 다르게 설정합니다.

| 항목             | 설정    |
| -------------- | ----- |
| Bake Into Pose | 체크 해제 |
| Based Upon     | Feet  |
| Offset         | 0     |

이 경우 애니메이션의 수직 이동이 Root Motion에 반영됩니다.

단, 실제 점프 높이와 착지 처리는 게임의 물리 시스템 또는 Root Motion 중 어느 쪽이 담당할지 결정해야 합니다.

중요

`Based Upon: Feet`는 Humanoid에서 발의 최저 위치를 기준으로 Root Transform의 수직 위치를 계산하는 옵션입니다. 특히 점프처럼 높이가 변하는 애니메이션에서 블렌딩 기준을 발에 맞추는 데 유용합니다.

반면 `Bake Into Pose`는 수직 이동을 Root Motion으로 사용할지, 본의 포즈에 포함할지를 결정합니다.

따라서 모든 애니메이션에 무조건 동일한 설정을 적용하는 것은 권장하지 않습니다.



## **4-5. Root Transform Position (XZ) 설정하기**

수평 이동도 중요합니다.

| 항목             | In-Place 애니메이션     | Root Motion 애니메이션  |
| -------------- | ------------------ | ------------------ |
| Bake Into Pose | 체크                 | 체크 해제              |
| Based Upon     | Original 또는 적절한 기준 | Original 또는 적절한 기준 |

- In-Place: 캐릭터가 제자리에서 걷고 실제 이동은 C# 코드가 담당합니다.
- Root Motion: 애니메이션에 기록된 이동량에 따라 캐릭터가 실제로 이동합니다.

예를 들어 게임 캐릭터를 WASD로 움직이는 방식이라면 In-Place 애니메이션을 사용하는 것이 관리하기 편리합니다.

## **4-6. 캐릭터별 Pivot 자동 보정 시스템**

캐릭터가 많아지면 매번 Inspector에서 위치를 수정하는 것은 비효율적입니다.

따라서 Unity에서 캐릭터의 발 위치를 측정하고 자동으로 보정하는 도구를 개발하는 것도 좋은 방법입니다.


예를 들어 다음과 같은 처리를 구현할 수 있습니다.

1. 캐릭터의 SkinnedMeshRenderer Bounds 분석
2. 캐릭터의 실제 발 위치 탐색
3. 지면과 발바닥 사이의 높이 계산
4. CharacterVisual의 Local Position 자동 보정
5. 보정 결과를 Scene View에서 확인

다음은 기본적인 위치 보정용 C# 예제입니다.

```

using UnityEngine;

public class CharacterGroundAligner : MonoBehaviour
{
    [SerializeField]
    private Transform characterVisual;

    [SerializeField]
    private LayerMask groundLayer;

    [SerializeField]
    private float rayStartHeight = 5f;

    public void AlignToGround()
    {
        if (characterVisual == null)
            return;

        Renderer[] renderers =
            characterVisual.GetComponentsInChildren<Renderer>();

        if (renderers.Length == 0)
            return;

        Bounds bounds = renderers[0].bounds;

        foreach (Renderer r in renderers)
        {
            bounds.Encapsulate(r.bounds);
        }

        Vector3 rayOrigin = new Vector3(
            bounds.center.x,
            bounds.max.y + rayStartHeight,
            bounds.center.z
        );

        if (Physics.Raycast(
            rayOrigin,
            Vector3.down,
            out RaycastHit hit,
            rayStartHeight * 2f + bounds.size.y,
            groundLayer))
        {
            float correction =
                hit.point.y - bounds.min.y;

            characterVisual.position +=
                Vector3.up * correction;
        }
    }
}

```

주의: 이 예제는 Renderer의 Bounds 최저점을 기준으로 보정하는 기본 구현입니다. 달리기나 점프 중에는 Bounds가 변하므로 캐릭터의 실제 발 본을 이용한 보정이 더 정확합니다. 가능하면 Editor에서 초기 보정 후 결과를 저장하는 방식을 권장합니다.

# **5. 전체 내용 요약 및 실무 체크리스트**

프로그래머가 새로운 캐릭터를 Unity 프로젝트에 추가할 때 다음 순서로 작업하면 됩니다.

**캐릭터 등록 체크리스트**

0/12 완료

Mixamo 또는 외부 사이트에서 캐릭터 FBX 확보

캐릭터 모델을 With Skin으로 다운로드

캐릭터 FBX의 Rig를 Humanoid로 설정

Avatar의 Bone Mapping 및 T-Pose 확인

애니메이션 FBX를 Without Skin으로 다운로드

애니메이션 FBX의 Rig를 Humanoid로 설정

애니메이션 원본 Avatar 지정

대상 캐릭터의 Animator에 애니메이션 Controller 연결

CharacterRoot와 CharacterVisual 계층 구성

캐릭터 발바닥 기준으로 Local Position 보정

Root Transform Position (Y) 설정 확인

Idle / Walk / Run / Jump 재생 및 지면 접촉 테스트

## **6. 참고 자료**

실제 개발 및 교육 자료를 만들 때 다음 공식 문서를 함께 제공하는 것을 권장합니다.

1. [Adobe Mixamo](https://www.mixamo.com/) — 캐릭터 및 애니메이션 에셋
2. [Unity Humanoid Avatar 설정](https://docs.unity.cn/Manual/ConfiguringtheAvatar.html) — 본 매핑과 T-Pose
3. [Unity Rig 설정](https://docs.unity.cn/Manual/FBXImporter-Rig.html) — Humanoid와 Generic 차이
4. [Unity Root Motion 설명](https://docs.unity.com/en-us/engine/6000.6/manual/animation-section/animation-mecanim/avatar-creationand-setup/root-motion) — Root Transform과 이동 처리
5. [Unity Animation Import Settings](https://docs.unity.cn/6000.6/Documentation/Manual/class-AnimationClip.html) — Bake Into Pose 및 Feet 설정

## **교육 자료의 핵심 메시지**

**프로그래머가 반드시 기억해야 할 세 가지**

1. **Humanoid Avatar**: 서로 다른 사람형 캐릭터의 애니메이션을 재사용하기 위한 표준화 기능입니다.
2. **CharacterRoot**: 캐릭터의 게임 내 이동과 회전 기준을 통일합니다.
3. **Root Transform**: 애니메이션이 캐릭터를 실제로 이동시키는 방식을 결정합니다.

이 세 가지를 구분하면 서로 다른 캐릭터 모델을 하나의 Unity 애니메이션 시스템에서 효율적으로 관리할 수 있습니다.

이 구성은 Unity 개발자 대상의 사내 기술 교육이나 신규 개발자 온보딩 문서의 기본 교재로 활용하기 좋습니다.