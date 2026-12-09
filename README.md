<div align="center">

# 🧱 Week 03 · FName · Grid · 에디터 설정

**엔진 기반 시스템 만들기**

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![DirectX 11](https://img.shields.io/badge/DirectX_11-107C10?style=for-the-badge&logo=xbox&logoColor=white)
![HLSL](https://img.shields.io/badge/HLSL-5E5E5E?style=for-the-badge)
![ImGui](https://img.shields.io/badge/ImGui-1E1E1E?style=for-the-badge)

*크래프톤 정글 게임테크랩 4기 · 3주차 · 팀 프로젝트*

</div>

---

## 📖 소개

엔진 전반에서 쓰는 기반 시스템을 만들었습니다. 저는 **FName, 그리드, ini 설정 저장, UUID 빌보드**를 맡았습니다.

## 🙋 내가 맡은 부분

| | 기능 | 내용 |
|:---:|---|---|
| 🏷️ | **FName** | NamePool 기반 문자열 인터닝, None 인덱스 처리 |
| 📐 | **Grid** | 5칸마다 선 알파를 다르게, 월드축 겹침 해결 |
| ⚙️ | **설정** | `editor.ini` 파서, ShowFlag 저장 · 복원 |
| 🔖 | **기타** | UUID 빌보드(AABB 기반 높이), 동적 버퍼 realloc, Color Palette |

> 📂 **주요 파일:** `FName.cpp`, `NamePool.cpp`, `IniParser.cpp`, `IniConfig.*`, `GraphicsManager.*`

## 🔁 동작 흐름

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart TD
    A["FName(&quot;Cube&quot;)"] --> B[NamePool 해시<br/>조회]
    B --> C{이미 있음?}
    C -- 예 --> D[기존 인덱스<br/>재사용]
    C -- 아니오 --> E[엔트리 추가 후<br/>인덱스 발급]
    D --> F[FName = 인덱스<br/>+ 번호]
    E --> F
    F --> G[정수 비교로<br/>빠른 이름 비교]
```

## 🚀 빌드 및 실행

`JungleTechLab_Week3.sln`을 Visual Studio 2022로 열고 빌드합니다. (Windows · x64)

## 👥 팀

| 팀원 | 내 커밋 |
|---|:---:|
| minkyole, HyeokJo, sadoe3, dlrudgh07 | 24개 (merge 제외) |

> 🏷️ 최종 제출본: [v1.0](https://github.com/minkyole/Jungle-week3/releases/tag/v1.0)

---

<div align="center">

[📚 전체 주차 보기 · Jungle-TechLab](https://github.com/minkyole/Jungle-TechLab)

</div>
