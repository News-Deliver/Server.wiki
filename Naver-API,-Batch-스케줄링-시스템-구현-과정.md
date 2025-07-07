# 1. 사용 기술 공부 
## 1.1 Naver API
Naver News API는 네이버 오픈 API 중 하나로, 네이버 뉴스 검색 결과를 JSON 형식으로 제공하는 서비스다.    
이를 통해 뉴스 기사의 제목, 링크, 설명, 발행일 등을 가져올 수 있다.

![image](https://github.com/user-attachments/assets/4f41386c-6878-48e1-bc4e-0ba693181b50)

엔드포인트: https://openapi.naver.com/v1/search/news.json   
인증: Client ID와 Client Secret 필요 (네이버 개발자 센터에서 발급)

쿼리 파라미터:   
* query: 검색어 (필수, URL 인코딩 필요).   
* display: 한 번에 반환할 결과 수 (기본 10, 최대 100).   
* start: 검색 시작 위치 (기본 1, 최대 1000).   
* sort: 정렬 방식 (sim: 유사도순, date: 최신순).    

* 사용 예시
```
GET https://openapi.naver.com/v1/search/news.json?query=코로나&display=10&start=1&sort=date
Header:
  X-Naver-Client-Id: YOUR_CLIENT_ID
  X-Naver-Client-Secret: YOUR_CLIENT_SECRET
```

* 응답 예시 
```
{
  "rss": {
    "version": "2.0",
    "channel": {
      "title": "Naver Open API - news ::'주식'",
      "link": "http://search.naver.com",
      "description": "Naver Search Result",
      "lastBuildDate": "Mon, 26 Sep 2016 11:01:35 +0900",
      "total": 2566589,
      "start": 1,
      "display": 10,
      "item": [
        {
          "title": "국내 주식형펀드서 사흘째 자금 순유출",
          "originallink": "http://app.yonhapnews.co.kr/YNA/Basic/SNS/r.aspx?c=AKR20160926019000008&did=1195m",
          "link": "http://openapi.naver.com/l?AAAC2NSwvCMBCEf832WJK06eOQg+kDLAqCXjyGJqUFk9i0Kv57t0VYdr+ZgZ35ZcJXQFPBIQFZbVBIKOtoDGYQ47o+ITkAa3Gc+SyxU28T4t5bNKyaHJ5glI7d6CBprdcGkvp0rYFldtLIi+mRl0lTFJRQFH4PyM7qz6TISZbmPFoFTfO04JyVnJE8smLADn3sBjlfmvMITFKF63Hbusuha+++xxc/Bc8nKskAAAA=",
          "description": "국내 주식형 펀드에서 사흘째 자금이 빠져나갔다. 26일 금융투자협회에 따르면 지난 22일 상장지수펀드(ETF)를 제외한 국내 주식형 펀드에서 126억원이 순유출됐다. 472억원이 들어오고 598억원이 펀드...",
          "pubDate": "Mon, 26 Sep 2016 07:50:00 +0900"
        }
      ]
    }
  }
}
```

* 공식 문서 : https://developers.naver.com/docs/serviceapi/search/news/news.md   

* 뉴스 검색을 하기 위해, AccessToken이 사용되지 않는다.
![image](https://github.com/user-attachments/assets/9f0c1578-051b-4250-b036-103610799432)

* 요청 파라미터 
![image](https://github.com/user-attachments/assets/6b265e9c-d3f6-444f-8722-b2d788b8e292)

* 문제 해결 방안 
네이버 API는 하나의 쿼리(날짜 || 시간)에 대해 최대 1000개의 데이터만 반환 가능(한번에 100개만 가능)   
만약, 하루에 네이버 뉴스에 1000개 이상의 데이터가 쌓인다고 한다면,   
이는 시간대 별로 나눠서 하루에 여러번의 시간대로 쿼리를 날려서 1000개 이상의 데이터를 수집해야 할 것 같음

## 1.2 Spring Batch 

## 1.3 Spring Scheduler 

# 2. 구현 과정 정리 

# 3. Trouble Shouting 

# 4. 출처(레퍼런스) 
Spring Batch 공식 문서 : https://docs.spring.io/spring-batch/reference/  
