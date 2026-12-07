---
layout: single
title:  "[프로젝트 일지] 0화 traffic-event-vlm 시작하기"
excerpt: "교통 영상에서 도로 위 이벤트를 탐지하는 YOLO + VLM 프로젝트의 출발점"
categories:
    - project
tag: [python, yolo, vlm, opencv, computer-vision]
toc: true
toc_sticky: true
author_profile: true
sidebar:
    nav: "docs"
---

<!--
  초안입니다. _drafts/ 폴더의 글은 사이트에 올라가지 않습니다.
  완성되면 파일을 _posts/YYYY-MM-DD-traffic-event-vlm-시작하기.md 로 옮기세요.
  미리보기: bundle exec jekyll serve --drafts
-->

[traffic-event-vlm 깃허브 저장소](https://github.com/mongchong/traffic-event-vlm)

# 🚦 왜 이 프로젝트를 시작했나

공개 교통 영상 데이터로 **도로 위 이벤트를 탐지**하는 개인 포트폴리오 프로젝트입니다.

> TODO: 이 주제를 고른 이유 (관심 계기, 풀고 싶은 문제)

# 🧩 구조 설계

객체 탐지는 YOLO로, 장면 해석은 VLM(Vision-Language Model)으로 나눠 맡기는 구조입니다.

```
교통 영상 ─▶ 프레임 추출 (OpenCV) ─▶ 객체 탐지 (YOLO) ─▶ 장면 해석 (VLM) ─▶ 이벤트 판단
```

> TODO: 두 모델을 나눈 이유. YOLO만으로는 부족하고 VLM만으로는 비싸거나 느린 점 등

# 🛠️ 개발 환경 구성

`requirements.txt`에 넣은 주요 라이브러리:

| 라이브러리 | 용도 |
|---|---|
| `opencv-python` | 영상 읽기, 프레임 추출 |
| `numpy` | 프레임 배열 처리 |
| `google-genai` | VLM(Gemini) API 호출 |
| `pydantic` | 모델 응답을 구조화된 데이터로 검증 |
| `tenacity` | API 호출 실패 시 재시도 |
| `python-dotenv` | API 키를 `.env`로 관리 |

> TODO: 환경 세팅하면서 막혔던 점이 있다면

# 🎯 다음 목표

- 탐지 파이프라인 완성
- 모델 경량화 · 추론 최적화

> TODO: 사용할 공개 데이터셋, 첫 실험 계획
