# API 요청 전문

## 로그인

### CURL

```
curl --request POST \
  --url https://app.srail.or.kr/apb/selectListApb01080_n.do \
  --header 'Accept: application/json' \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: Mozilla/5.0 (Linux; Android 5.1.1; LGM-V300K Build/N2G47H) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/39.0.0.0 Mobile Safari/537.36SRT-APP-Android V.1.0.6' \
  --cookie 'WMONID=Vt_V1bY1yVP; JSESSIONID_XEBEC=x2mt6rHxFQsaNNfacoauPkJrtolfqbfyvfmIYhqP5Odrj1MPJ1SxVQageTOZdx9G.YXBwL05FV19BUFBDT04wMS0y' \
  --data '{
	"auto": "Y",
	"check": "Y",
	"page": "menu",
	"deviceKey": "-",
	"customerYn": "",
	"login_referer": "https://api.srail.or.kr/main/main.do",
	"srchDvCd": "1",
	"srchDvNm": "아이디",
	"hmpgPwdCphd": "비밀번호"
}'
```

## 로그아웃

## 열차조회

## 예약