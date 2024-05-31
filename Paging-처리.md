# 페이징에 관련된 전체 컨트롤러

![paging 관련 controller](https://github.com/semi-project-team/PSMC/assets/158137025/bfa74308-9e4d-4dac-a82d-e2ec81069a75)

## 1. 현재 몇 페이지인지에 대한 데이터를 url 을 통해 받아 옵니다

![page1](https://github.com/semi-project-team/PSMC/assets/158137025/da8d8fb3-530e-4fa4-8b3f-318168b5b38d)

## 2. 동적 쿼리문을 사용하기 위한 준비

![Group 9](https://github.com/semi-project-team/PSMC/assets/158137025/c9b61079-856a-468e-8e38-633881b77f80)

## 3. 페이징 처리

![Group 19](https://github.com/semi-project-team/PSMC/assets/158137025/b53802cd-dfbf-4dcb-ae7b-e1a5839a2185)

pagination 을 통해서 페이지에 대한 정보를 controller 에게 제공

@Pathvariable 을 통해서 취득한 뷰 페이지에서 요구하는 페이지에 대한 데이터의 범위를 결정 할 수 있습니다

현재 theralink 의 경우 프로젝트를 한페이지에 5개의 데이터를 보여주기로 했습니다

따라서 현재 보여 줘야 데이터의 첫번째 데이터의 index 번호는

(현재 페이지 - 1) * 5 

입니다

index 번호를 사용하는 이유는 mysql 의 경우 데이터의 순서를 0 부터 시작하는 체계를 가지고 있고 따라서
```
0~4
5~9
10~14
```
이런 식으로 데이터를 묶어서 사용 해야 합니다

따라서 limit 의 첫번째 인자인 몇번째 index 번호 부터 시작할지를 제공을 해야 원하는 데이터의 꾸러미를 받을 수 있습니다
![page4](https://github.com/semi-project-team/PSMC/assets/158137025/ab9e55e1-3cd8-4526-aec7-a2ef089c086b)


## 4. 동적 쿼리문

![Group 10](https://github.com/semi-project-team/PSMC/assets/158137025/34cd211e-10db-482a-98cc-324b3808de86)

