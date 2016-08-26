# 개요
* 외부에서 Trigger를 받고 빌드 머신을 실행할 준비를 하거나 간단한 작업을 직접 수행한다.
* 클라우드에서 실행되며 모든 통합/배포 로직을 수행하며 관리 UI를 위한 REST API를 제공한다.
* 클라우드를 이용해서 동작하며 클라우드 플러그인을 통해 서로 다른 클라우드를 지원할 수 있게 한다.
* Trigger, 빌드 머신을 셋업하고 제어하는 과정을 플러그인을 통해 확장할 수 있으며 이를 통해 다양한 소스 저장소, 다양한 클라우드 상의 가상 기계를 지원한다.
* 관리/조회 API는 관리 UI가 호출해서 사용하는 REST API로 각종 설정과 조회(예: 빌드 목록 및 각 빌드 성공 여부)할 수 있는 기능을 제공한다.

# 핵심 개념

## Trigger
* 외부(소스 저장소)에서 훅을 통해 통합/배포 엔진으로 전달되는 것을 Trigger라고 한다.
* Trigger는 소스 저장소마다 정의된 각각의 형식을 가진다. 이 형식에서 필요한 정보를 뽑아낼 수 있어야 한다.

## Trigger Handler
* Trigger를 처리하는 통합/배포 엔진 내부의 핸들러
* Trigger를 받으면 검증 후 연결된 beaver.yaml에 기술된 대로 Task를 실행한다.

## Project
* beaver.yaml이 설정되는 단위
* 여러 개의 저장소가 하나의 Project로 묶일 수 있다.
* 각 저장소에서 오는 Trigger를 어떻게 처리할 것인지는 beaver.yaml에 기술한다. 

## Task Instance
* Task를 실행하는 방식을 기술한 것
* Task Instance는 다음과 같은 정보를 담고 있다.
** 어떤 Trigger를 받았을 때 실행되어야 하는지
** 어떤 Task를 어떤 파라미터와 함께 실행해야 하는지
** Task들이 순서대로 실행되어야 하는지, 동시에 실행되어야 하는지

# 핵심 모듈
* 핵심 모듈은 구현과 깊은 관련이 있어 변경될 수 있다.

## TriggerHandler
* Trigger 실행의 Entry Point다.
* Trigger가 들어오면 정해진 일을 수행한다. 수행되는 일은 모든 Trigger에 대해 동일하다.
** Trigger를 검증한다.
** beaver.yaml 로드한다.
** beaver.yaml에 설정된 TaskInstance 실행한다.

## TriggerIdentifier
* 다음 과정을 통해 Trigger를 검증한다.
** Trigger가 어떤 소스 저장소에서 온 것인지 판단한다.
** 어떤 이벤트가 발생한 것인지 판단한다.
** 필요한 데이터가 무엇인지 판단한다.

## Datastore
* Project및 연결된 beaver.yaml의 위치 정보를 저장한다.
* 사용되는 실제 저장 공간은 클라우드에 따라 달라지므로, 플러거블해서 설치되는 클라우드에 따라 적절한 저장 공간을 사용할 수 있게 해야 한다.
* Datastore에서 Project 정보을 읽어서 사용하는 모듈은 TriggerHandler지만, Project를 저장하는 것은 다른 Handler에서 일어난다.

## ConfigLoader
* beaver.yaml을 로드한다.

## TaskInstanceRunner
* TaskInstance를 실제로 수행하고, 그 결과를 리턴한다.


