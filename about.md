---
layout: page
title: About
permalink: /about/
---
<style>
  .about-profile { display: flex; align-items: center; gap: 18px; margin: 30px 0 8px; }
  .about-profile img { width: 72px; height: 72px; border-radius: 50%; border: 1px solid var(--line); }
  .about-profile .name { margin: 0; font-size: 1.15rem; font-weight: 800; color: var(--ink); }
  .about-profile .links { margin: 2px 0 0; font-size: 14.5px; }
</style>

<div class="about-profile">
  <img src="{{ site.profile.avatar }}" alt="" width="72" height="72">
  <div>
    <p class="name">{{ site.profile.name }}</p>
    <p class="links"><a href="{{ site.profile.github }}" rel="me">GitHub</a> · <a href="{{ '/feed.xml' | relative_url }}">RSS</a></p>
  </div>
</div>

## 이 블로그에 대해

공부하거나 직접 만들어 보다가 막혔던 내용을 정리하는 곳입니다. 명령어나 개념을 나열하기보다, 처음 보는 사람도 글만 읽고 따라 할 수 있도록 왜 그렇게 동작하는지까지 적으려고 합니다. 수치나 사실은 공식 문서와 공개 자료로 확인한 뒤에 쓰고, 출처는 글 끝에 남깁니다.

## 다루는 주제

| 분야 | 지금까지 쓴 내용 |
|---|---|
| C언어 | 헤더·소스 분리, extern과 static, 링커 오류 |
| 딥러닝 | CNN의 층별 텐서 변화, Transformer 인코더와 셀프 어텐션 |
| 보안 | DDoS 증폭 공격, BYOVD와 커널 안티치트 |
| 서버·개발 도구 | Ubuntu VPS 배포, Git과 GitHub 협업, 유지보수와 문서화 |

전체 목록은 [카테고리]({{ '/categories/' | relative_url }})와 [아카이브]({{ '/archives/' | relative_url }})에서 볼 수 있습니다.

## 블로그를 만든 방법

블로그 서비스를 쓰지 않고 GitHub Pages(Jekyll)로 직접 만들었습니다. 화면 폭에 따라 바뀌는 레이아웃, 글 오른쪽 목차, 다크 모드, 검색을 직접 구현했고 소스는 [GitHub 저장소](https://github.com/shm3041/shm3041.github.io)에 공개되어 있습니다.

글에서 틀린 내용을 발견하면 저장소의 [Issues](https://github.com/shm3041/shm3041.github.io/issues)에 남겨 주세요. 확인한 뒤 고치고, 무엇을 고쳤는지 글에 적어 두겠습니다.
