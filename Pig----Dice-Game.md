
# CodingPot

## 기획 목표

React, GitFlow를 통한 Pig-Dice Game 만들기

---

## 팀 소개

- [조주선](https://github.com/jusunjo)
- [유아름](https://github.com/youahleum)
- [임수빈](https://github.com/imzzuu)
- [오세준](https://github.com/SejuneOh)

--- 

## 요구사항 

- n명의 플레이어가 참여(n=1: PvC, n<4(3+Computer))
- 시계방향으로 턴을 진행하며 각 턴 당 시도횟수는 무제한
- Roll or Stop을 선택
- Roll 시 1이 나오면 해당 턴에서 획득한 모든 점수는 박탈, 턴 종료
- Stop 시 해당 턴에서 획득한 점수 보전
- 가장 먼저 100점을 획득한 플레이어(또는 컴퓨터)가 승리
- 컴퓨터의 게임 진행 알고리듬은 Roll을 1회 이상 진행하는 Random 진행으로 적용

--- 

## 설계 및 Issue
---
**설계 환경** : React, Redux-toolkit

<br/>

###  Work Flow
---
* 개요, 요구사항 확립 
    -  Readme.md, wiki 작성
* 디자인 설계 
     -  피그마 
* 마크업 구현
    - 컴포넌트 별 마크업 작성
* 기능 설계 및 구현
    - 주사위 돌리기 구현
    - Hold 구현
    - 1이 나왔을 때, User 변경 및 누적값 초기화

