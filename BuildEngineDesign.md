# 개요
빌드, 테스트 절차를 기술한 Task를 주어진 인자에 따라 실행한다.

# 핵심 개념

## Context
* Task를 실행함에 있어 필요한 기능들에 대한 접근을 제공한다.
* Context는 여러 개의 ContextPart로 구성된다.

## ContextPart
* ContextPart는 필요한 기능을 별도로 추가할 수 있도록 해준다.
* GCloudContextPart는 구글 클라우드를 사용하기 위한 접근 기능을 제공하며 이를 위해 구글 클라우드 인증서가 필요하다. 인증서는 Config에 파일에 명시한다.

## Config
* beaver.yaml이라는 고정된 파일 이름을 사용하며, 이 파일의 형식은 YAML이다.
* beaver.yaml을 로드하여 Task 실행에 필요한 데이터를 가져온다.
* beaver.yaml은 사용자가 최소로 설정해야 하는 것이다.

## Logger
* 빌드, 테스트 절차를 실행하면서 발생한 정보를 기록한다.

## Task
* 빌드 / 테스트 절차를 기술하기 위한 최소 단위의 일을 정의한다.
* 여러 Task의 조합은 다른 Task로 정의될 수 있다.


# Task의 조합 방법

## seq
seq(tasks)는 주어진 Task 순차적으로 실행하는 Task를 리턴한다.

## par
par(tasks)는 주어진 Task를 병렬적으로 실행하는 Task를 리턴한다.

