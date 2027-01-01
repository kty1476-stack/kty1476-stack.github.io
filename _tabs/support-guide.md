---
title: 지원금 찾기
icon: fas fa-hand-holding-usd
order: 1
permalink: /support-guide/
---

지금 상황에 맞는 제도를 먼저 고르고, 자세한 조건은 각 글에서 확인하세요. 신청 기한이 정해진 제도는 아래에 따로 모았고, 기한이 지나면 마감으로 표시합니다.

## 신청 기한이 정해진 제도

{% assign today_num = site.time | date: '%Y%m%d' | plus: 0 %}
{% assign dated = site.posts | where_exp: 'p', 'p.apply_end' | sort: 'apply_end' | reverse %}
<table>
<thead><tr><th>신청 마감일</th><th>상태</th><th>제도</th></tr></thead>
<tbody>
{% for p in dated %}{% assign end_num = p.apply_end | date: '%Y%m%d' | plus: 0 %}<tr><td>{{ p.apply_end | date: '%Y.%m.%d' }}</td><td>{% if end_num < today_num %}마감{% else %}<strong>접수 중</strong>{% endif %}</td><td><a href="{{ p.url | relative_url }}">{{ p.title | remove: '[정부지원금] ' | escape }}</a></td></tr>
{% endfor %}</tbody>
</table>

표의 상태는 {{ site.time | date: '%Y년 %-m월 %-d일' }} 기준입니다. 예산이 먼저 소진되거나 지역별 일정이 다를 수 있으니 신청 전에 담당 기관에 확인해 주세요.

## 임신·출산

- [첫만남이용권, 첫째 200만 원·둘째 이상 300만 원]({{ '/posts/first-meeting-voucher-2026/' | relative_url }})
- [건강보험 임신·출산 진료비, 기본 지원액과 사용기한]({{ '/posts/pregnancy-childbirth-health-insurance-voucher/' | relative_url }})
- [고위험 임산부 의료비 지원, 분만 후 신청 기한과 지원 범위]({{ '/posts/high-risk-pregnancy-medical-support/' | relative_url }})
- [임신 사전건강관리 검사비, 검사 전에 신청하세요]({{ '/posts/preconception-health-test-support/' | relative_url }})
- [청소년산모 임신·출산 의료비, 120만원 한도와 사용기한]({{ '/posts/young-mother-pregnancy-medical-support/' | relative_url }})
- [해산급여 대상과 출산예정일 4주 전 신청 안내]({{ '/posts/government-childbirth-benefit-guide/' | relative_url }})
- [여성장애인 출산비용 지원, 태아 1명 기준 120만원]({{ '/posts/disabled-women-childbirth-support-2026/' | relative_url }})
- [고용보험 미적용자 출산급여, 150만 원과 신청 기한 확인]({{ '/posts/employment-uninsured-childbirth-benefit/' | relative_url }})
- [영구 불임 예상 난자·정자 냉동 지원, 채취일 기준 신청기한]({{ '/posts/fertility-preservation-freezing-support/' | relative_url }})
- [입양숙려기간 모자지원, 출산 전후 신청 기한 확인]({{ '/posts/adoption-deliberation-mother-baby-support/' | relative_url }})
- [건설근로자 새가족 출산 축하지원금, 현금과 꾸러미를 구분해요]({{ '/posts/construction-worker-new-family-grant-2026/' | relative_url }})
- [선천성대사이상 검사비, 출생 후 1년 이내 신청해요]({{ '/posts/newborn-metabolic-screening-cost-support/' | relative_url }})
- [선천성 난청 검사비, 출생일부터 1년 이내 신청해요]({{ '/posts/newborn-hearing-test-cost-support/' | relative_url }})
- [미숙아·선천성이상아 의료비, 퇴원 후 6개월 안에 확인해요]({{ '/posts/premature-congenital-infant-medical-support/' | relative_url }})
- [기저귀·조제분유 지원, 월 지원액과 출생 후 신청 시기]({{ '/posts/diaper-formula-voucher-2026/' | relative_url }})

## 육아휴직·출산휴가

- [출산전후휴가 급여, 30일 상한과 신청기한 확인해요]({{ '/posts/maternity-leave-benefit-application-guide/' | relative_url }})
- [배우자 출산전후휴가 급여, 지원금액과 신청기한 확인해요]({{ '/posts/spouse-childbirth-leave-benefit-guide/' | relative_url }})
- [난임치료휴가 급여와 11월 27일 변경 기준]({{ '/posts/infertility-leave-pay-november-change/' | relative_url }})
- [육아휴직급여 일반 기준, 월 상한과 신청 기한]({{ '/posts/parental-leave-benefit-general-application/' | relative_url }})
- [육아기 근로시간 단축급여, 주 40시간에서 30시간으로 줄이면 얼마일까요]({{ '/posts/childcare-reduced-hours-benefit/' | relative_url }})

## 아동·양육

- [부모급여 신청, 0세 월 100만 원·1세 월 50만 원]({{ '/posts/parent-benefit-2026-application/' | relative_url }})
- [2026 아동수당, 9세 미만 대상과 지역별 지급액 확인]({{ '/posts/child-allowance-2026-regional-payment/' | relative_url }})
- [가정양육수당, 24개월 이후 지원 대상과 신청 시점]({{ '/posts/home-childcare-allowance-guide/' | relative_url }})
- [한부모가족 아동양육비 월 23만원, 2026년 신청 기준]({{ '/posts/single-parent-child-support-2026/' | relative_url }})
- [청소년한부모 아동양육비 월 37만~40만원, 연중 신청 안내]({{ '/posts/young-single-parent-child-support-2026/' | relative_url }})
- [청소년부모 아동양육비, 자녀 1명당 월 25만원과 신청 기준]({{ '/posts/young-parents-childcare-allowance-2026/' | relative_url }})
- [양육비 선지급, 소득기준 폐지는 2026년 10월 29일부터예요]({{ '/posts/child-support-advance-october-change/' | relative_url }})
- [입양아동 양육수당 월 20만원, 연중 신청 기준을 확인해요]({{ '/posts/adopted-child-parenting-allowance-2026/' | relative_url }})
- [디딤씨앗통장, 저축액에 더하는 월 최대 10만 원]({{ '/posts/didim-seed-savings-2026/' | relative_url }})
- [여성청소년 생리용품 바우처, 연 16만8천 원 신청 안내]({{ '/posts/youth-menstrual-products-voucher-2026/' | relative_url }})
- [2027년 스포츠강좌이용권, 11월 9일부터 수강료 지원 신청]({{ '/posts/sports-course-voucher-2027-november-application/' | relative_url }})

## 장애인·발달 지원

- [장애인연금, 2026년 기초급여와 연중 신청 안내]({{ '/posts/disability-pension-2026-application/' | relative_url }})
- [장애수당 월 6만 원, 신청 대상과 시설 수급자 기준]({{ '/posts/disability-allowance-2026-application/' | relative_url }})
- [장애아동수당, 대상별 월 지급액과 상시 신청 방법]({{ '/posts/disabled-child-allowance-guide/' | relative_url }})
- [발달재활서비스 월 18만~26만원, 지역 접수부터 확인해요]({{ '/posts/developmental-rehabilitation-voucher-2026/' | relative_url }})
- [언어발달지원 월 18만~24만원, 장애 부모 가정의 신청 기준]({{ '/posts/language-development-support-voucher/' | relative_url }})
- [2027년 장애인스포츠강좌이용권, 월 11만원 한도와 신청 기간]({{ '/posts/disabled-sports-voucher-2027-application/' | relative_url }})

## 청년·장학금

- [2027학년도 1학기 국가장학금 1차 신청과 바뀌는 지원구간]({{ '/posts/national-scholarship-2027-first-application/' | relative_url }})
- [2026학년도 2학기 국가장학금 2차 신청, 9월 9일 오후 6시에 끝나요]({{ '/posts/gukgajanghakgeum-2cha/' | relative_url }})
- [희망사다리Ⅰ유형 장학금, 2026년 2학기 9월 18일 신청 마감]({{ '/posts/huimangsadari-janghakgeum-2026-2/' | relative_url }})
- [2026 현장실습 지원금 본신청 시작, 직업계고 3학년 최대 360만 원]({{ '/posts/hyeonjang-silseup-jiwongeum/' | relative_url }})
- [청년미래적금 2차 신청, 10월 16일 오후 6시 30분 마감]({{ '/posts/youth-future-savings-second-deadline/' | relative_url }})
- [자립준비청년 자립수당 월 50만원과 상시 신청 안내]({{ '/posts/independent-youth-allowance-2026/' | relative_url }})

## 실업·구직·직업훈련

- [국민취업지원제도 Ⅰ유형, 구직촉진수당 월 60만 원·최대 6개월]({{ '/posts/employment-support-2026-jobseeking-allowance/' | relative_url }})
- [국민내일배움카드, 5년간 훈련비 지원과 신청 방법]({{ '/posts/national-learning-card-training-support/' | relative_url }})
- [직업능력개발수당, 훈련일별 금액과 신청 시점]({{ '/posts/vocational-training-allowance-2026/' | relative_url }})
- [조기재취업수당, 재취업 후 청구 시점과 남은 급여 계산]({{ '/posts/early-reemployment-allowance-claim/' | relative_url }})
- [광역구직활동비, 이동·숙박비와 활동 종료 후 신청기한]({{ '/posts/wide-area-job-search-expenses/' | relative_url }})
- [고용보험 이주비, 취업으로 이사할 때 신청 기한 확인]({{ '/posts/employment-insurance-relocation-benefit/' | relative_url }})
- [고용보험 상병급여, 구직 중 아팠을 때 청구 기한과 지급 기준]({{ '/posts/employment-insurance-sickness-claim/' | relative_url }})

## 산업재해

- [산재 휴업급여, 하루 평균임금의 70% 계산과 청구 기한]({{ '/posts/industrial-accident-temporary-disability-benefits/' | relative_url }})
- [산재 부분휴업급여, 치료 중 근무한 날은 어떻게 계산할까요]({{ '/posts/industrial-injury-partial-work-benefit/' | relative_url }})
- [산재 장해급여, 14급 일시금 55일분의 의미와 청구 기한]({{ '/posts/industrial-accident-disability-lump-sum/' | relative_url }})
- [산재 상병보상연금, 요양 2년 후 청구 요건과 등급별 금액]({{ '/posts/industrial-injury-compensation-pension/' | relative_url }})
- [산재 직업훈련수당, 훈련 신청과 첫 수당 청구는 언제 할까요]({{ '/posts/industrial-injury-job-training-allowance/' | relative_url }})
- [산재 유족급여, 유족보상일시금 1,300일분은 언제 적용되나요]({{ '/posts/industrial-survivors-lump-sum/' | relative_url }})

## 의료비·돌봄

- [2025년 의료비 본인부담상한액 초과금 환급, 1인당 평균 136만 원 돌려받아요]({{ '/posts/bonin-budam-sanghanje-hwangeup/' | relative_url }})
- [재난적의료비, 퇴원·최종진료 다음 날부터 180일 이내 신청]({{ '/posts/catastrophic-medical-cost-2026-deadline/' | relative_url }})
- [성인 암환자 의료비 지원, 연간 한도와 신청 순서]({{ '/posts/adult-cancer-medical-cost-support/' | relative_url }})
- [노인 무릎인공관절 수술 지원, 수술 전 신청이 중요해요]({{ '/posts/senior-knee-surgery-support/' | relative_url }})
- [노인 개안수술 지원, 수술 전에 신청해야 해요]({{ '/posts/senior-eye-surgery-before-application/' | relative_url }})
- [보훈의료대상자 치매검사·치료비 지원, 중복 수급은 확인해요]({{ '/posts/veterans-dementia-cost-support/' | relative_url }})
- [정신건강 심리상담 바우처 8회, 지역 접수부터 확인해요]({{ '/posts/mental-health-counselling-voucher-2026/' | relative_url }})
- [국가무형유산 전승자 암 치료비 지원, 11월 24일까지 신청]({{ '/posts/heritage-transmitters-cancer-care-2026/' | relative_url }})
- [가사·간병 방문지원, 월 이용시간과 본인부담금 확인]({{ '/posts/home-care-visit-voucher-2026/' | relative_url }})
- [일상돌봄 서비스, 기본서비스 이용시간과 본인부담 안내]({{ '/posts/daily-care-service-hours-copayment/' | relative_url }})

## 생활비·노후·주거

- [긴급복지 생계지원, 갑작스러운 위기 때 상담하는 방법]({{ '/posts/emergency-welfare-livelihood-2026/' | relative_url }})
- [기초연금 2026년 금액과 연중 신청 방법]({{ '/posts/basic-pension-2026-application/' | relative_url }})
- [근로장려금 반기신청 9월 15일 마감, 대상이라면 꼭 확인하세요]({{ '/posts/geunrojangryeogeum-bangisinchung/' | relative_url }})
- [2025년 소득분 근로장려금 기한 후 신청, 12월 1일까지 확인해요]({{ '/posts/earned-income-2025-late-application/' | relative_url }})
- [에너지바우처 하절기 사용 9월 30일 종료, 신청은 12월 31일까지 열려 있어요]({{ '/posts/eneoji-baucheo-sinchung/' | relative_url }})
- [농식품바우처, 2026년 신청 대상과 가구별 지원액]({{ '/posts/food-voucher-2026-application/' | relative_url }})
- [2026 문화누리카드 연 15만 원, 신청은 11월 30일까지예요]({{ '/posts/munhwa-nuri-card-2026/' | relative_url }})
- [전세사기피해 최소보장제, 신청 시점과 지원 기준]({{ '/posts/jeonse-fraud-minimum-guarantee-2026/' | relative_url }})
- [장제급여 80만원, 신청 대상과 절차 확인]({{ '/posts/funeral-benefit-2026-guide/' | relative_url }})

## 신청 전에 확인할 세 가지

1. **신청일부터 지원되는지, 소급되는지** 확인하세요. 수술비나 검사비처럼 먼저 신청하고 진행해야 하는 제도가 있습니다.
2. **소득 기준의 연도**를 확인하세요. 기준 중위소득과 지급액은 해마다 바뀝니다.
3. **비슷한 제도와 함께 받을 수 있는지** 물어보세요. 중복 지급이 제한되면 먼저 받은 금액을 빼고 주는 경우가 있습니다.

금액과 자격은 글마다 적힌 확인일 기준입니다. 최종 판단은 담당 기관의 안내를 따라 주세요.
