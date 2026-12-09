# AIR LINK — 냉·난방기 A/S 기사 스케줄 관리 시스템

> 고객 접수 → **관리자 배정** → 기사 보고 → 만족도로 이어지는 A/S 순환 구조에서, 관리자가 기사에게 일을 배정하는 화면

![Java](https://img.shields.io/badge/Java_17-437291?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![MyBatis](https://img.shields.io/badge/MyBatis-000000?style=flat-square)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![FullCalendar](https://img.shields.io/badge/FullCalendar-2C3E50?style=flat-square)

## 한눈에 보기

| 구분        | 내용                                                                    |
| ----------- | ----------------------------------------------------------------------- |
| 팀·기간     | 4인 · 2026.09.08 ~ 09.17 (10일)                                          |
| **내 담당** | **관리자 일정 관리 화면 전체 — Controller 부터 CSS 까지**                 |
| 기술        | Java 17 · Spring Boot · MyBatis · MariaDB · Thymeleaf · FullCalendar      |
| 원본 저장소 | [`ung-Jin/Schedule`](https://github.com/ung-Jin/Schedule) 의 fork         |
| 작업일지    | [Notion](https://scratched-ceramic-15c.notion.site/AS-3d590bcc7b07806ea692f1d4b17e1024) |

화면 하나를 받아 **화면 → JS → Controller → Service → Mapper → DB** 한 세로줄을 끝까지 맡았습니다.

## 내가 담당한 부분

| 기능              | 하는 일                                                                        | 파일                                                                                                        |
| ----------------- | ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| **일정 캘린더**   | 기준 날짜가 다른 접수와 배정을 한 달력에 올리고, 상태를 네 가지 색으로 구분합니다 | [`admin_schedule.js`](src/main/resources/static/js/pages/schedule/admin_schedule.js)                          |
| **기사 배정**     | 접수·기사·날짜·시간을 받아 일정을 만들고, 그 접수를 배정완료로 바꿉니다           | [`ScheduleService`](src/main/java/com/green/Schedule/schedule/service/ScheduleService.java)                   |
| **중복 배정 검증** | 같은 기사의 시간대가 겹치면 저장 전에 막고, 충돌한 기사명과 시간을 함께 알립니다  | [`admin_schedule.js#L214`](src/main/resources/static/js/pages/schedule/admin_schedule.js#L214)                |
| **조회 쿼리**     | 스케줄·기사·접수를 한 번에 가져오고, 이 조회 전용 resultMap 으로 받습니다         | [`schedule-mapper.xml`](src/main/resources/mapper/schedule-mapper.xml)                                       |
| **화면 틀·스타일** | 달력과 배정 폼의 배치를 잡고, 상태 색 범례까지 직접 짰습니다                      | [`admin_schedule.css`](src/main/resources/static/css/pages/schedule/admin_schedule.css)                      |

<details><summary>팀원 담당</summary>

| 기능        | 범위                                        |
| ----------- | ------------------------------------------- |
| A/S 접수    | 고객이 증상과 희망일을 넣어 접수하는 화면    |
| 기사 보고   | 배정받은 기사가 처리 결과를 올리는 화면      |
| 만족도 조사 | 처리가 끝난 뒤 고객이 평가하는 화면          |
| 회원·로그인 | 가입, 로그인, 역할에 따른 화면 분기          |

</details>

## 프로젝트 화면

![관리자 일정 관리](docs/admin-schedule.png)

접수(희망일)와 배정(확정일)이 한 달력에 올라가고, 상태를 색으로 구분합니다. 하루에 일정이 몰리면 **`+N` 으로 접어** 칸이 넘치지 않게 했습니다.

## 핵심 코드

| 주제                   | 판단                                                                                                                             | 코드                                                                                             |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| 두 기준 날짜를 한 달력에 | 접수는 `wishDate`(희망일), 배정은 `fixDate`(확정일)로 **기준이 다릅니다.** 이미 배정된 접수는 빼서 같은 건이 두 번 나오지 않게 했습니다 | [`admin_schedule.js#L22`](src/main/resources/static/js/pages/schedule/admin_schedule.js#L22)      |
| 하루에 몰릴 때          | FullCalendar 기본 `+more` 를 끄고 **직접 접었습니다.** 기본 동작은 날짜를 옮겨 버려서 기사 대시보드와 흐름이 달라집니다               | [`admin_schedule.js#L101`](src/main/resources/static/js/pages/schedule/admin_schedule.js#L101)    |
| 시간 겹침 판별          | 구간 겹침을 **한 줄로** 적었습니다. 네 경우로 나눠 쓰면 경계에서 틀리기 쉽습니다                                                     | [`admin_schedule.js#L225`](src/main/resources/static/js/pages/schedule/admin_schedule.js#L225)    |
| 기사 필터              | 서버를 다시 부르지 않고 **받아 둔 목록을 그 자리에서 다시 걸렀습니다.** 기사 5명에 10일짜리 과제라 서버 왕복이 더 손해였습니다          | [`admin_schedule.js#L22`](src/main/resources/static/js/pages/schedule/admin_schedule.js#L22)      |
| 배정과 상태 변경        | 일정 저장과 접수 상태 `ASSIGNED` 변경을 **한 요청에서 이어서** 처리했습니다. 둘을 떼어 두면 배정이 끝난 접수가 달력에 계속 남습니다    | [`ScheduleService#L41`](src/main/java/com/green/Schedule/schedule/service/ScheduleService.java#L41) |
| 조회 전용 resultMap     | 공용 resultMap 을 돌려쓰지 않고 **이 조회에서 실제로 SELECT 되는 열만** 매핑했습니다 (아래 문제 해결)                                 | [`schedule-mapper.xml#L17`](src/main/resources/mapper/schedule-mapper.xml#L17)                    |

```js
// 두 구간이 겹치는가 — 시작이 상대 끝보다 앞이고, 상대 시작이 내 끝보다 앞이면 겹친다
return startTime < existingEnd && existingStart < endTime;
```

## 문제 해결

**상태 변수 하나가 세 DTO 에 똑같이 들어갔습니다**

`ScheduleDTO` · `EngineerDTO` · `RequestDTO` 세 클래스에는 각각 `status` 변수가 있습니다. 스케줄 목록을 조회했더니 **그 세 변수에 모두 스케줄 상태값 하나가 들어가 있었습니다.** 기사 상태(`WORK`)여야 할 자리에도, 접수 상태(`ASSIGNED`)여야 할 자리에도 스케줄 상태가 들어 있었습니다.

SQL 이 아니라 **resultMap 재사용**이 원인이었습니다.

```sql
SELECT ... , S.STATUS AS STATUS     -- STATUS 는 이 하나뿐이다
FROM AS_SCHEDULE S
LEFT JOIN ENGINEER E ON ...
LEFT JOIN REQUEST  R ON ...
```

쿼리가 돌려주는 `STATUS` 열은 하나인데 `engineer` 와 `request` resultMap **모두** `STATUS` 를 매핑하고 있었습니다. `association` 으로 그대로 재사용하니 그 하나뿐인 열이 세 변수에 전부 들어갔습니다.

열에 별칭을 더 붙이는 대신 **이 조회 전용 resultMap 을 따로** 만들었습니다. 실제로 SELECT 되는 열만 매핑하니 `STATUS` 가 애초에 들어갈 자리가 없습니다.
→ [`schedule-mapper.xml#L17`](src/main/resources/mapper/schedule-mapper.xml#L17)

**배운 것** — resultMap 을 돌려쓰면 코드는 짧아지지만, 열 이름이 겹치면 **예외도 안 나고 값만 틀립니다.** 그래서 SQL 만 한참 들여다봤습니다. 조회마다 필요한 열이 다르면 조회 전용 resultMap 을 따로 두는 쪽이 안전합니다.

## 보완할 점

- 중복 배정 검증이 **화면에서만** 이뤄집니다. 같은 요청을 직접 보내면 막히지 않아, 서버에서도 한 번 더 확인해야 합니다.
- 배정 저장과 접수 상태 변경이 **한 트랜잭션으로 묶여 있지 않습니다.** 뒤쪽이 실패하면 일정은 생겼는데 접수는 미배정으로 남습니다.
- 기사 근무 시간(`WORK_START_TIME`·`WORK_END_TIME`)을 배정할 때 보지 않습니다.
- 배정 취소·변경 화면이 없습니다. 10일 안에 접수 → 배정 → 보고 흐름을 먼저 세웠습니다.

## 배운 점

1. **짧아지는 코드가 늘 좋은 건 아닙니다.** resultMap 을 돌려쓰면 줄은 줄지만, 열 이름이 겹치면 예외 없이 값만 틀립니다.
2. **기준이 다른 데이터를 한 화면에 올릴 때는 기준부터 정합니다.** 접수는 희망일, 배정은 확정일이라는 걸 먼저 못 박고 나서야 달력이 정리됐습니다.
3. **화면 검증은 서버 검증이 아닙니다.** 이 과제에서는 화면에서만 막았는데, 다음 과제부터는 같은 규칙을 서버에서도 확인했습니다.


