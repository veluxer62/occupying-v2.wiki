# API 요청 전문

## 로그인

### CURL

```
curl --request POST \
  --url https://app.srail.or.kr/apb/selectListApb01080_n.do \
  --header 'Accept: application/json' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --header 'User-Agent: Mozilla/5.0 (Linux; Android 5.1.1; LGM-V300K Build/N2G47H) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/39.0.0.0 Mobile Safari/537.36SRT-APP-Android V.1.0.6' \
  --data auto=Y \
  --data check=Y \
  --data page=menu \
  --data deviceKey=- \
  --data customerYn= \
  --data login_referer=https://app.srail.or.kr/main/main.do \
  --data srchDvCd=1 \
  --data srchDvNm=아이디 \
  --data 'hmpgPwdCphd=비밀번호'
```

### Parameter

- `srchDvNm`: 로그인 아이디
- `hmpgPwdCphd`: 로그인 비밀번호

<details>
<summary>Reponse</summary>
<div>

#### 로그인 성공

```
{
  "userMap": {
    "deviceKey": "-",
    "BTDT": "1901-01-01",
    "PBL_DISC_MG_NO": "",
    "requestJSessionTime": 1623561559604,
    "UUID": "",
    "KR_JSESSIONID": "JSESSIONID=세션ID;Path=/",
    "USER_KEY": "0000000000",
    "USER_DV": null,
    "wctNo": "00000",
    "strDeviceInfo": "",
    "CUST_SRT_CD": "P",
    "CUST_NM": "홍길동",
    "MB_CRD_NO": "0000000000",
    "POSI_NM": "",
    "PBL_DISC_CD": "",
    "PBL_DISC_NM": "",
    "DPT_NM": "",
    "MBL_PHONE": "010-0000-0000",
    "GOFF_RS_STN_CD": "",
    "WCTNO": "00000",
    "CUST_CL_CD": "N",
    "GRD_NM": "",
    "SEX_DV_CD": "M",
    "SR_JSESSIONID": "JSESSIONID=세션ID;Path=/",
    "USR_PWD_CPHD": "비밀번호",
    "DSCP_YN": "N",
    "TGT_DTRM_YN": "",
    "CUST_MG_NO": "MP0000000000",
    "ABRD_RS_STN_CD": "0000",
    "uuid": ""
  },
  "commandMap": {
    "auto": "Y",
    "check": "Y",
    "page": "menu",
    "deviceKey": "-",
    "customerYn": "",
    "login_referer": "https://app.srail.or.kr/main/main.do",
    "srchDvCd": "1",
    "srchDvNm": "계정ID",
    "hmpgPwdCphd": "비밀번호",
    "login_idIdx": "1",
    "login_idVal": "0000000000",
    "login_check": "Y",
    "login_auto": "Y"
  }
}
```

#### 로그인 실패

로그인 실패 시 `strResult`와 `MSG`를 확인한다.

```
{
  "MSG": "정상적으로 로그인되었습니다.",
  "page": "menu",
  "userMap": {
    "deviceKey": "-",
    "BTDT": "1901-01-01",
    "PBL_DISC_MG_NO": "",
    "requestJSessionTime": 1623561559604,
    "UUID": "",
    "KR_JSESSIONID": "JSESSIONID=세션ID;Path=/",
    "USER_KEY": "0000000000",
    "USER_DV": null,
    "wctNo": "00000",
    "strDeviceInfo": "",
    "CUST_SRT_CD": "P",
    "CUST_NM": "홍길동",
    "MB_CRD_NO": "0000000000",
    "POSI_NM": "",
    "PBL_DISC_CD": "",
    "PBL_DISC_NM": "",
    "DPT_NM": "",
    "MBL_PHONE": "010-0000-0000",
    "GOFF_RS_STN_CD": "",
    "WCTNO": "00000",
    "CUST_CL_CD": "N",
    "GRD_NM": "",
    "SEX_DV_CD": "M",
    "SR_JSESSIONID": "JSESSIONID=세션ID;Path=/",
    "USR_PWD_CPHD": "비밀번호",
    "DSCP_YN": "N",
    "TGT_DTRM_YN": "",
    "CUST_MG_NO": "MP0000000000",
    "ABRD_RS_STN_CD": "0000",
    "uuid": ""
  },
  "commandMap": {
    "auto": "Y",
    "check": "Y",
    "page": "menu",
    "deviceKey": "-",
    "customerYn": "",
    "login_referer": "https://app.srail.or.kr/main/main.do",
    "srchDvCd": "1",
    "srchDvNm": "계정ID",
    "hmpgPwdCphd": "비밀번호",
    "login_idIdx": "1",
    "login_idVal": "0000000000",
    "login_check": "Y",
    "login_auto": "Y"
  },
  "strResult": "FAIL",
  "msgTxt": "로그인 상태에서는 사용하실수 없습니다.",
  "RTNCD": "Y"
}
```
</div>
</details>

## 로그아웃

### CURL

```
curl --request POST \
  --url https://app.srail.or.kr/login/loginOut.do \
  --header 'Accept: application/json' \
  --header 'User-Agent: Mozilla/5.0 (Linux; Android 5.1.1; LGM-V300K Build/N2G47H) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/39.0.0.0 Mobile Safari/537.36SRT-APP-Android V.1.0.6'
```

<details>
<summary>Reponse</summary>
<div>

```
{
  "noticeMap": {
    "BODY": "<p style=\"text-align: center;\"><a href=\"https://etk.srail.kr/cms/article/view.do?postNo=369&amp;pageId=TK0502000000\" target=\"_self\"><img alt=\"\" src=\"http://www.srail.or.kr/editor/2021/05/28/20210528164129860.361797.png\" ></a></p>",
    "ROWNUMBER": 1,
    "IS_NOTICE": "N",
    "SUBJ": "SRT 올바른 승차권 이용안내"
  },
  "bannerListMap": [
    {
      "smry": "마스크 착용! 선택이 아닌 의무입니다!\n(2020. 11. 13.(금)부터 마스크 미착용 시 과태료 10만원 부과)",
      "bnadTp": "02",
      "source": "http://www.srail.or.kr/cms/attach/image.do?source=lxSBbBpR4ZCchT60%2FrQFpsbmvS4ip1eYNdQHaPpW0ISRWnXpPNTmlGzl372q3gFhqgJ5A7EIYW3ov5UBiAmX8kZeCZGGoY4K6UtdJGxtMjKgC5PHgiPcUWni4Ipcz5PtOH3JE1iR4MaP4FEUbjGihLYJOr0pnMUwoigG9BVQupYov%2FOqswzce%2B347%2B8LUPHc",
      "bnadNo": "212",
      "closeYmd": "20210630",
      "url": "https://etk.srail.co.kr/cms/article/view.do?postNo=327&pageId=TK0502000000",
      "startYmd": "20201119",
      "isNewWin": "Y",
      "subj": "마스크 착용! 선택이 아닌 의무입니다!"
    },
    {
      "smry": "SRT 승차권 10% 할인쿠폰→",
      "bnadTp": "02",
      "source": "http://www.srail.or.kr/cms/attach/image.do?source=Yu5NLgSbNEwIfba0fc6s4Z86TuneAEka%2B%2BjYoc26fs0jg9CpB84%2BwQ4nYWsLfmpHPDu7cD3UEPDJvdHcGZWemjtf7vKZZXHKW4Y1koFbYZzI3AMn8oc2lgPE%2F9BYx5xrM7f7cj5j%2FH4C2fLCGiBa47uBHm2JQSrCzemW%2F8zqgX0ozNKmEC8EfEwNQoVNSnSg",
      "bnadNo": "209",
      "closeYmd": "20210630",
      "url": "https://bit.ly/3nr1EuA",
      "startYmd": "20201008",
      "isNewWin": "Y",
      "subj": "SRT 승차권 10% 할인쿠폰→"
    },
    {
      "smry": "이제 SRT 플레이하세요",
      "bnadTp": "02",
      "source": "http://www.srail.or.kr/cms/attach/image.do?source=Yu5NLgSbNEwIfba0fc6s4ZqSncE1RHXKpoKN4EjVf23uVIjfxmQPqKLj24dGE6dg7T9a3cnLgPNbBtIXO9wzVQczp2jGEFuMkjzvzBxRKhED9Y3%2FI%2BLfToUff7AqBUl6l38dh7CQXzeEpb1tPrpLPDJLU5X%2FCmTgktJ3KRrUk3bSLKARPwyl%2FMKd%2BCZPhlfG",
      "bnadNo": "210",
      "closeYmd": "20210630",
      "url": "https://bit.ly/310rsnv",
      "startYmd": "20201028",
      "isNewWin": "Y",
      "subj": "이제 SRT 플레이하세요"
    }
  ],
  "commandMap": {
    "myTicketYn": "N",
    "myRegularTicketYn": "N",
    "isEnableUpdate": "N",
    "isForceUpdate": "N",
    "AOS_VERSION": "1.0.5",
    "iOS_VERSION": "1.0.5"
  },
  "userMap": {
    "USER_KEY": "-",
    "USER_DV": "",
    "wctNo": "",
    "deviceKey": "-",
    "uuid": "",
    "deviceId": "-"
  }
}
```

</div>
</details>

## 열차조회

### CURL

```
curl --request POST \
  --url https://app.srail.or.kr/ara/selectListAra10007_n.do \
  --header 'Accept: application/json' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --header 'User-Agent: Mozilla/5.0 (Linux; Android 5.1.1; LGM-V300K Build/N2G47H) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/39.0.0.0 Mobile Safari/537.36SRT-APP-Android V.1.0.6' \
  --data chtnDvCd=1 \
  --data arriveTime=N \
  --data seatAttCd=015 \
  --data psgNum=1 \
  --data trnGpCd=109 \
  --data stlbTrnClsfCd=05 \
  --data dptDt=20210701 \
  --data dptTm=000000 \
  --data arvRsStnCd=0020 \
  --data dptRsStnCd=0551
```

### Parameter

- `dptDt`: 출발일
- `dptTm`: 출발시간
- `arvRsStnCd`: 도착지 코드 ([열차 역 코드 참고](#코드))
- `dptRsStnCd`: 출발지 코드 ([열차 역 코드 참고](#코드))

<details>
<summary>Reponse</summary>
<div>

```
{
  "ErrorMsg": "",
  "ErrorCode": "0",
  "resultMap": [
    {
      "msgCd": "IRG000000",
      "seandYo": "N",
      "wctNo": "81301",
      "qryCnqeCnt": 10,
      "strResult": "SUCC",
      "msgTxt": "정상처리되었습니다",
      "fllwPgExt2": null,
      "fllwPgExt": "Y",
      "uuid": "APP061314385800070920000000000000-",
      "cgPsId": "korail"
    }
  ],
  "outDataSets": {
    "dsOutput1": [
      {
        "etcRsvPsbCdNm": "-",
        "rcvdAmt": "00000000052900",
        "sprmRsvPsbStr": "예약가능",
        "trnOrdrNo": 0,
        "gnrmRsvPsbStr": "예약가능",
        "gnrmRsvPsbColor": "#8e1a3cff",
        "runTm": "0235",
        "sprmRsvPsbColor": "#8e1a3cff",
        "arvTm": "080500",
        "fresRsvPsbCdNm": null,
        "runDt": "20210701",
        "stlbDturDvCd": "",
        "ocurDlayTnum": 0,
        "seatAttCd": "015",
        "rcvdFare": "00000000023800",
        "arvStnConsOrdr": "000020",
        "sprmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
        "rsvWaitPsbCdNm": "-",
        "chtnDvCd": "1",
        "rsvWaitPsbCd": "-2",
        "seatSelect": "",
        "dptStnRunOrdr": "000001",
        "stlbTrnClsfCd": "17",
        "trainDiscGenRt": "0000.00",
        "dptTm": "053000",
        "stmpRsvPsbFlgCd": "YY",
        "trnNstpLeadInfo": "",
        "arvDt": "20210701",
        "gnrmRsvPsbCdNm": "예약하기/좌석선택",
        "gnrmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
        "trnGpCd": "300",
        "sprmRsvPsbCdNm": "예약하기/좌석선택",
        "payTable": "",
        "dptRsStnCd": "0551",
        "ymsAplFlg": "Y",
        "fresOprCno": 0,
        "doReserv": "",
        "timeTable": "",
        "stndRsvPsbCdNm": "-",
        "dptStnConsOrdr": "000001",
        "arvRsStnCd": "0020",
        "dptDt": "20210701",
        "trnNo": "301",
        "arvStnRunOrdr": "000008",
        "trnCpsCd5": "",
        "trnCpsCd3": "",
        "trnCpsCd4": "",
        "trnCpsCd1": "X",
        "trnCpsCd2": ""
      },
      {
        "etcRsvPsbCdNm": "-",
        "rcvdAmt": "00000000052900",
        "sprmRsvPsbStr": "예약가능",
        "trnOrdrNo": 1,
        "gnrmRsvPsbStr": "예약가능",
        "gnrmRsvPsbColor": "#8e1a3cff",
        "runTm": "0223",
        "sprmRsvPsbColor": "#8e1a3cff",
        "arvTm": "082300",
        "fresRsvPsbCdNm": null,
        "runDt": "20210701",
        "stlbDturDvCd": "",
        "ocurDlayTnum": 0,
        "seatAttCd": "015",
        "rcvdFare": "00000000023800",
        "arvStnConsOrdr": "000020",
        "sprmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
        "rsvWaitPsbCdNm": "-",
        "chtnDvCd": "1",
        "rsvWaitPsbCd": "-2",
        "seatSelect": "",
        "dptStnRunOrdr": "000001",
        "stlbTrnClsfCd": "17",
        "trainDiscGenRt": "0000.00",
        "dptTm": "060000",
        "stmpRsvPsbFlgCd": "YY",
        "trnNstpLeadInfo": "",
        "arvDt": "20210701",
        "gnrmRsvPsbCdNm": "예약하기/좌석선택",
        "gnrmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
        "trnGpCd": "300",
        "sprmRsvPsbCdNm": "예약하기/좌석선택",
        "payTable": "",
        "dptRsStnCd": "0551",
        "ymsAplFlg": "Y",
        "fresOprCno": 0,
        "doReserv": "",
        "timeTable": "",
        "stndRsvPsbCdNm": "-",
        "dptStnConsOrdr": "000001",
        "arvRsStnCd": "0020",
        "dptDt": "20210701",
        "trnNo": "303",
        "arvStnRunOrdr": "000006",
        "trnCpsCd5": "",
        "trnCpsCd3": "",
        "trnCpsCd4": "",
        "trnCpsCd1": "X",
        "trnCpsCd2": ""
      },
      {
        "etcRsvPsbCdNm": "-",
        "rcvdAmt": "00000000052900",
        "sprmRsvPsbStr": "예약가능",
        "trnOrdrNo": 2,
        "gnrmRsvPsbStr": "예약가능",
        "gnrmRsvPsbColor": "#8e1a3cff",
        "runTm": "0235",
        "sprmRsvPsbColor": "#8e1a3cff",
        "arvTm": "090500",
        "fresRsvPsbCdNm": null,
        "runDt": "20210701",
        "stlbDturDvCd": "",
        "ocurDlayTnum": 0,
        "seatAttCd": "015",
        "rcvdFare": "00000000023800",
        "arvStnConsOrdr": "000020",
        "sprmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
        "rsvWaitPsbCdNm": "-",
        "chtnDvCd": "1",
        "rsvWaitPsbCd": "-2",
        "seatSelect": "",
        "dptStnRunOrdr": "000001",
        "stlbTrnClsfCd": "17",
        "trainDiscGenRt": "0000.00",
        "dptTm": "063000",
        "stmpRsvPsbFlgCd": "YY",
        "trnNstpLeadInfo": "",
        "arvDt": "20210701",
        "gnrmRsvPsbCdNm": "예약하기/좌석선택",
        "gnrmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
        "trnGpCd": "300",
        "sprmRsvPsbCdNm": "예약하기/좌석선택",
        "payTable": "",
        "dptRsStnCd": "0551",
        "ymsAplFlg": "Y",
        "fresOprCno": 0,
        "doReserv": "",
        "timeTable": "",
        "stndRsvPsbCdNm": "-",
        "dptStnConsOrdr": "000001",
        "arvRsStnCd": "0020",
        "dptDt": "20210701",
        "trnNo": "305",
        "arvStnRunOrdr": "000008",
        "trnCpsCd5": "",
        "trnCpsCd3": "",
        "trnCpsCd4": "",
        "trnCpsCd1": "X",
        "trnCpsCd2": ""
      },
      {
        "etcRsvPsbCdNm": "-",
        "rcvdAmt": "00000000052900",
        "sprmRsvPsbStr": "예약가능",
        "trnOrdrNo": 3,
        "gnrmRsvPsbStr": "예약가능",
        "gnrmRsvPsbColor": "#8e1a3cff",
        "runTm": "0223",
        "sprmRsvPsbColor": "#8e1a3cff",
        "arvTm": "092300",
        "fresRsvPsbCdNm": null,
        "runDt": "20210701",
        "stlbDturDvCd": "",
        "ocurDlayTnum": 0,
        "seatAttCd": "015",
        "rcvdFare": "00000000023800",
        "arvStnConsOrdr": "000020",
        "sprmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
        "rsvWaitPsbCdNm": "-",
        "chtnDvCd": "1",
        "rsvWaitPsbCd": "-2",
        "seatSelect": "",
        "dptStnRunOrdr": "000001",
        "stlbTrnClsfCd": "17",
        "trainDiscGenRt": "0000.00",
        "dptTm": "070000",
        "stmpRsvPsbFlgCd": "YY",
        "trnNstpLeadInfo": "",
        "arvDt": "20210701",
        "gnrmRsvPsbCdNm": "예약하기/좌석선택",
        "gnrmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
        "trnGpCd": "300",
        "sprmRsvPsbCdNm": "예약하기/좌석선택",
        "payTable": "",
        "dptRsStnCd": "0551",
        "ymsAplFlg": "Y",
        "fresOprCno": 0,
        "doReserv": "",
        "timeTable": "",
        "stndRsvPsbCdNm": "-",
        "dptStnConsOrdr": "000001",
        "arvRsStnCd": "0020",
        "dptDt": "20210701",
        "trnNo": "307",
        "arvStnRunOrdr": "000006",
        "trnCpsCd5": "",
        "trnCpsCd3": "",
        "trnCpsCd4": "",
        "trnCpsCd1": "X",
        "trnCpsCd2": ""
      },
      {
        "etcRsvPsbCdNm": "-",
        "rcvdAmt": "00000000052900",
        "sprmRsvPsbStr": "예약가능",
        "trnOrdrNo": 4,
        "gnrmRsvPsbStr": "예약가능",
        "gnrmRsvPsbColor": "#8e1a3cff",
        "runTm": "0240",
        "sprmRsvPsbColor": "#8e1a3cff",
        "arvTm": "094500",
        "fresRsvPsbCdNm": null,
        "runDt": "20210701",
        "stlbDturDvCd": "",
        "ocurDlayTnum": 0,
        "seatAttCd": "015",
        "rcvdFare": "00000000023800",
        "arvStnConsOrdr": "000020",
        "sprmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
        "rsvWaitPsbCdNm": "-",
        "chtnDvCd": "1",
        "rsvWaitPsbCd": "-2",
        "seatSelect": "",
        "dptStnRunOrdr": "000001",
        "stlbTrnClsfCd": "17",
        "trainDiscGenRt": "0000.00",
        "dptTm": "070500",
        "stmpRsvPsbFlgCd": "YY",
        "trnNstpLeadInfo": "",
        "arvDt": "20210701",
        "gnrmRsvPsbCdNm": "예약하기/좌석선택",
        "gnrmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
        "trnGpCd": "300",
        "sprmRsvPsbCdNm": "예약하기/좌석선택",
        "payTable": "",
        "dptRsStnCd": "0551",
        "ymsAplFlg": "Y",
        "fresOprCno": 0,
        "doReserv": "",
        "timeTable": "",
        "stndRsvPsbCdNm": "-",
        "dptStnConsOrdr": "000001",
        "arvRsStnCd": "0020",
        "dptDt": "20210701",
        "trnNo": "309",
        "arvStnRunOrdr": "000009",
        "trnCpsCd5": "",
        "trnCpsCd3": "",
        "trnCpsCd4": "",
        "trnCpsCd1": "X",
        "trnCpsCd2": ""
      },
      {
        "etcRsvPsbCdNm": "-",
        "rcvdAmt": "00000000052900",
        "sprmRsvPsbStr": "예약가능",
        "trnOrdrNo": 5,
        "gnrmRsvPsbStr": "예약가능",
        "gnrmRsvPsbColor": "#8e1a3cff",
        "runTm": "0230",
        "sprmRsvPsbColor": "#8e1a3cff",
        "arvTm": "095500",
        "fresRsvPsbCdNm": null,
        "runDt": "20210701",
        "stlbDturDvCd": "",
        "ocurDlayTnum": 0,
        "seatAttCd": "015",
        "rcvdFare": "00000000023800",
        "arvStnConsOrdr": "000020",
        "sprmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
        "rsvWaitPsbCdNm": "-",
        "chtnDvCd": "1",
        "rsvWaitPsbCd": "-2",
        "seatSelect": "",
        "dptStnRunOrdr": "000001",
        "stlbTrnClsfCd": "17",
        "trainDiscGenRt": "0000.00",
        "dptTm": "072500",
        "stmpRsvPsbFlgCd": "YY",
        "trnNstpLeadInfo": "",
        "arvDt": "20210701",
        "gnrmRsvPsbCdNm": "예약하기/좌석선택",
        "gnrmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
        "trnGpCd": "300",
        "sprmRsvPsbCdNm": "예약하기/좌석선택",
        "payTable": "",
        "dptRsStnCd": "0551",
        "ymsAplFlg": "Y",
        "fresOprCno": 0,
        "doReserv": "",
        "timeTable": "",
        "stndRsvPsbCdNm": "-",
        "dptStnConsOrdr": "000001",
        "arvRsStnCd": "0020",
        "dptDt": "20210701",
        "trnNo": "311",
        "arvStnRunOrdr": "000007",
        "trnCpsCd5": "",
        "trnCpsCd3": "",
        "trnCpsCd4": "",
        "trnCpsCd1": "X",
        "trnCpsCd2": ""
      },
      {
        "etcRsvPsbCdNm": "-",
        "rcvdAmt": "00000000052900",
        "sprmRsvPsbStr": "예약가능",
        "trnOrdrNo": 6,
        "gnrmRsvPsbStr": "예약가능",
        "gnrmRsvPsbColor": "#8e1a3cff",
        "runTm": "0223",
        "sprmRsvPsbColor": "#8e1a3cff",
        "arvTm": "102300",
        "fresRsvPsbCdNm": null,
        "runDt": "20210701",
        "stlbDturDvCd": "",
        "ocurDlayTnum": 0,
        "seatAttCd": "015",
        "rcvdFare": "00000000023800",
        "arvStnConsOrdr": "000020",
        "sprmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
        "rsvWaitPsbCdNm": "-",
        "chtnDvCd": "1",
        "rsvWaitPsbCd": "-2",
        "seatSelect": "",
        "dptStnRunOrdr": "000001",
        "stlbTrnClsfCd": "17",
        "trainDiscGenRt": "0000.00",
        "dptTm": "080000",
        "stmpRsvPsbFlgCd": "YY",
        "trnNstpLeadInfo": "",
        "arvDt": "20210701",
        "gnrmRsvPsbCdNm": "예약하기/좌석선택",
        "gnrmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
        "trnGpCd": "300",
        "sprmRsvPsbCdNm": "예약하기/좌석선택",
        "payTable": "",
        "dptRsStnCd": "0551",
        "ymsAplFlg": "Y",
        "fresOprCno": 0,
        "doReserv": "",
        "timeTable": "",
        "stndRsvPsbCdNm": "-",
        "dptStnConsOrdr": "000001",
        "arvRsStnCd": "0020",
        "dptDt": "20210701",
        "trnNo": "313",
        "arvStnRunOrdr": "000006",
        "trnCpsCd5": "",
        "trnCpsCd3": "",
        "trnCpsCd4": "",
        "trnCpsCd1": "X",
        "trnCpsCd2": ""
      },
      {
        "etcRsvPsbCdNm": "-",
        "rcvdAmt": "00000000052900",
        "sprmRsvPsbStr": "예약가능",
        "trnOrdrNo": 7,
        "gnrmRsvPsbStr": "예약가능",
        "gnrmRsvPsbColor": "#8e1a3cff",
        "runTm": "0245",
        "sprmRsvPsbColor": "#8e1a3cff",
        "arvTm": "105000",
        "fresRsvPsbCdNm": null,
        "runDt": "20210701",
        "stlbDturDvCd": "",
        "ocurDlayTnum": 0,
        "seatAttCd": "015",
        "rcvdFare": "00000000023800",
        "arvStnConsOrdr": "000020",
        "sprmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
        "rsvWaitPsbCdNm": "-",
        "chtnDvCd": "1",
        "rsvWaitPsbCd": "-2",
        "seatSelect": "",
        "dptStnRunOrdr": "000001",
        "stlbTrnClsfCd": "17",
        "trainDiscGenRt": "0000.00",
        "dptTm": "080500",
        "stmpRsvPsbFlgCd": "YY",
        "trnNstpLeadInfo": "",
        "arvDt": "20210701",
        "gnrmRsvPsbCdNm": "예약하기/좌석선택",
        "gnrmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
        "trnGpCd": "300",
        "sprmRsvPsbCdNm": "예약하기/좌석선택",
        "payTable": "",
        "dptRsStnCd": "0551",
        "ymsAplFlg": "Y",
        "fresOprCno": 0,
        "doReserv": "",
        "timeTable": "",
        "stndRsvPsbCdNm": "-",
        "dptStnConsOrdr": "000001",
        "arvRsStnCd": "0020",
        "dptDt": "20210701",
        "trnNo": "315",
        "arvStnRunOrdr": "000010",
        "trnCpsCd5": "",
        "trnCpsCd3": "",
        "trnCpsCd4": "",
        "trnCpsCd1": "X",
        "trnCpsCd2": ""
      },
      {
        "etcRsvPsbCdNm": "-",
        "rcvdAmt": "00000000052900",
        "sprmRsvPsbStr": "예약가능",
        "trnOrdrNo": 8,
        "gnrmRsvPsbStr": "예약가능",
        "gnrmRsvPsbColor": "#8e1a3cff",
        "runTm": "0210",
        "sprmRsvPsbColor": "#8e1a3cff",
        "arvTm": "111000",
        "fresRsvPsbCdNm": null,
        "runDt": "20210701",
        "stlbDturDvCd": "",
        "ocurDlayTnum": 0,
        "seatAttCd": "015",
        "rcvdFare": "00000000023800",
        "arvStnConsOrdr": "000020",
        "sprmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
        "rsvWaitPsbCdNm": "-",
        "chtnDvCd": "1",
        "rsvWaitPsbCd": "-2",
        "seatSelect": "",
        "dptStnRunOrdr": "000001",
        "stlbTrnClsfCd": "17",
        "trainDiscGenRt": "0000.00",
        "dptTm": "090000",
        "stmpRsvPsbFlgCd": "YY",
        "trnNstpLeadInfo": "",
        "arvDt": "20210701",
        "gnrmRsvPsbCdNm": "예약하기/좌석선택",
        "gnrmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
        "trnGpCd": "300",
        "sprmRsvPsbCdNm": "예약하기/좌석선택",
        "payTable": "",
        "dptRsStnCd": "0551",
        "ymsAplFlg": "Y",
        "fresOprCno": 0,
        "doReserv": "",
        "timeTable": "",
        "stndRsvPsbCdNm": "-",
        "dptStnConsOrdr": "000001",
        "arvRsStnCd": "0020",
        "dptDt": "20210701",
        "trnNo": "317",
        "arvStnRunOrdr": "000004",
        "trnCpsCd5": "",
        "trnCpsCd3": "",
        "trnCpsCd4": "",
        "trnCpsCd1": "X",
        "trnCpsCd2": ""
      },
      {
        "etcRsvPsbCdNm": "-",
        "rcvdAmt": "00000000052900",
        "sprmRsvPsbStr": "예약가능",
        "trnOrdrNo": 9,
        "gnrmRsvPsbStr": "예약가능",
        "gnrmRsvPsbColor": "#8e1a3cff",
        "runTm": "0236",
        "sprmRsvPsbColor": "#8e1a3cff",
        "arvTm": "114100",
        "fresRsvPsbCdNm": null,
        "runDt": "20210701",
        "stlbDturDvCd": "",
        "ocurDlayTnum": 0,
        "seatAttCd": "015",
        "rcvdFare": "00000000023800",
        "arvStnConsOrdr": "000020",
        "sprmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
        "rsvWaitPsbCdNm": "-",
        "chtnDvCd": "1",
        "rsvWaitPsbCd": "-2",
        "seatSelect": "",
        "dptStnRunOrdr": "000001",
        "stlbTrnClsfCd": "17",
        "trainDiscGenRt": "0000.00",
        "dptTm": "090500",
        "stmpRsvPsbFlgCd": "YY",
        "trnNstpLeadInfo": "",
        "arvDt": "20210701",
        "gnrmRsvPsbCdNm": "예약하기/좌석선택",
        "gnrmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
        "trnGpCd": "300",
        "sprmRsvPsbCdNm": "예약하기/좌석선택",
        "payTable": "",
        "dptRsStnCd": "0551",
        "ymsAplFlg": "Y",
        "fresOprCno": 0,
        "doReserv": "",
        "timeTable": "",
        "stndRsvPsbCdNm": "-",
        "dptStnConsOrdr": "000001",
        "arvRsStnCd": "0020",
        "dptDt": "20210701",
        "trnNo": "319",
        "arvStnRunOrdr": "000008",
        "trnCpsCd5": "",
        "trnCpsCd3": "",
        "trnCpsCd4": "",
        "trnCpsCd1": "X",
        "trnCpsCd2": ""
      }
    ],
    "dsOutput0": [
      {
        "msgCd": "IRG000000",
        "seandYo": "N",
        "wctNo": "81301",
        "qryCnqeCnt": 10,
        "strResult": "SUCC",
        "msgTxt": "정상처리되었습니다",
        "fllwPgExt2": null,
        "fllwPgExt": "Y",
        "uuid": "APP061314385800070920000000000000-",
        "cgPsId": "korail"
      }
    ]
  },
  "commandMap": {
    "chtnDvCd": "1",
    "arriveTime": "N",
    "seatAttCd": "015",
    "psgNum": "1",
    "trnGpCd": "109",
    "stlbTrnClsfCd": "05",
    "dptDt": "20210701",
    "dptTm": "000000",
    "arvRsStnCd": "0020",
    "dptRsStnCd": "0551"
  },
  "trainListMap": [
    {
      "etcRsvPsbCdNm": "-",
      "rcvdAmt": "00000000052900",
      "sprmRsvPsbStr": "예약가능",
      "trnOrdrNo": 0,
      "gnrmRsvPsbStr": "예약가능",
      "gnrmRsvPsbColor": "#8e1a3cff",
      "runTm": "0235",
      "sprmRsvPsbColor": "#8e1a3cff",
      "arvTm": "080500",
      "fresRsvPsbCdNm": null,
      "runDt": "20210701",
      "stlbDturDvCd": "",
      "ocurDlayTnum": 0,
      "seatAttCd": "015",
      "rcvdFare": "00000000023800",
      "arvStnConsOrdr": "000020",
      "sprmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
      "rsvWaitPsbCdNm": "-",
      "chtnDvCd": "1",
      "rsvWaitPsbCd": "-2",
      "seatSelect": "",
      "dptStnRunOrdr": "000001",
      "stlbTrnClsfCd": "17",
      "trainDiscGenRt": "0000.00",
      "dptTm": "053000",
      "stmpRsvPsbFlgCd": "YY",
      "trnNstpLeadInfo": "",
      "arvDt": "20210701",
      "gnrmRsvPsbCdNm": "예약하기/좌석선택",
      "gnrmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
      "trnGpCd": "300",
      "sprmRsvPsbCdNm": "예약하기/좌석선택",
      "payTable": "",
      "dptRsStnCd": "0551",
      "ymsAplFlg": "Y",
      "fresOprCno": 0,
      "doReserv": "",
      "timeTable": "",
      "stndRsvPsbCdNm": "-",
      "dptStnConsOrdr": "000001",
      "arvRsStnCd": "0020",
      "dptDt": "20210701",
      "trnNo": "301",
      "arvStnRunOrdr": "000008",
      "trnCpsCd5": "",
      "trnCpsCd3": "",
      "trnCpsCd4": "",
      "trnCpsCd1": "X",
      "trnCpsCd2": ""
    },
    {
      "etcRsvPsbCdNm": "-",
      "rcvdAmt": "00000000052900",
      "sprmRsvPsbStr": "예약가능",
      "trnOrdrNo": 1,
      "gnrmRsvPsbStr": "예약가능",
      "gnrmRsvPsbColor": "#8e1a3cff",
      "runTm": "0223",
      "sprmRsvPsbColor": "#8e1a3cff",
      "arvTm": "082300",
      "fresRsvPsbCdNm": null,
      "runDt": "20210701",
      "stlbDturDvCd": "",
      "ocurDlayTnum": 0,
      "seatAttCd": "015",
      "rcvdFare": "00000000023800",
      "arvStnConsOrdr": "000020",
      "sprmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
      "rsvWaitPsbCdNm": "-",
      "chtnDvCd": "1",
      "rsvWaitPsbCd": "-2",
      "seatSelect": "",
      "dptStnRunOrdr": "000001",
      "stlbTrnClsfCd": "17",
      "trainDiscGenRt": "0000.00",
      "dptTm": "060000",
      "stmpRsvPsbFlgCd": "YY",
      "trnNstpLeadInfo": "",
      "arvDt": "20210701",
      "gnrmRsvPsbCdNm": "예약하기/좌석선택",
      "gnrmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
      "trnGpCd": "300",
      "sprmRsvPsbCdNm": "예약하기/좌석선택",
      "payTable": "",
      "dptRsStnCd": "0551",
      "ymsAplFlg": "Y",
      "fresOprCno": 0,
      "doReserv": "",
      "timeTable": "",
      "stndRsvPsbCdNm": "-",
      "dptStnConsOrdr": "000001",
      "arvRsStnCd": "0020",
      "dptDt": "20210701",
      "trnNo": "303",
      "arvStnRunOrdr": "000006",
      "trnCpsCd5": "",
      "trnCpsCd3": "",
      "trnCpsCd4": "",
      "trnCpsCd1": "X",
      "trnCpsCd2": ""
    },
    {
      "etcRsvPsbCdNm": "-",
      "rcvdAmt": "00000000052900",
      "sprmRsvPsbStr": "예약가능",
      "trnOrdrNo": 2,
      "gnrmRsvPsbStr": "예약가능",
      "gnrmRsvPsbColor": "#8e1a3cff",
      "runTm": "0235",
      "sprmRsvPsbColor": "#8e1a3cff",
      "arvTm": "090500",
      "fresRsvPsbCdNm": null,
      "runDt": "20210701",
      "stlbDturDvCd": "",
      "ocurDlayTnum": 0,
      "seatAttCd": "015",
      "rcvdFare": "00000000023800",
      "arvStnConsOrdr": "000020",
      "sprmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
      "rsvWaitPsbCdNm": "-",
      "chtnDvCd": "1",
      "rsvWaitPsbCd": "-2",
      "seatSelect": "",
      "dptStnRunOrdr": "000001",
      "stlbTrnClsfCd": "17",
      "trainDiscGenRt": "0000.00",
      "dptTm": "063000",
      "stmpRsvPsbFlgCd": "YY",
      "trnNstpLeadInfo": "",
      "arvDt": "20210701",
      "gnrmRsvPsbCdNm": "예약하기/좌석선택",
      "gnrmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
      "trnGpCd": "300",
      "sprmRsvPsbCdNm": "예약하기/좌석선택",
      "payTable": "",
      "dptRsStnCd": "0551",
      "ymsAplFlg": "Y",
      "fresOprCno": 0,
      "doReserv": "",
      "timeTable": "",
      "stndRsvPsbCdNm": "-",
      "dptStnConsOrdr": "000001",
      "arvRsStnCd": "0020",
      "dptDt": "20210701",
      "trnNo": "305",
      "arvStnRunOrdr": "000008",
      "trnCpsCd5": "",
      "trnCpsCd3": "",
      "trnCpsCd4": "",
      "trnCpsCd1": "X",
      "trnCpsCd2": ""
    },
    {
      "etcRsvPsbCdNm": "-",
      "rcvdAmt": "00000000052900",
      "sprmRsvPsbStr": "예약가능",
      "trnOrdrNo": 3,
      "gnrmRsvPsbStr": "예약가능",
      "gnrmRsvPsbColor": "#8e1a3cff",
      "runTm": "0223",
      "sprmRsvPsbColor": "#8e1a3cff",
      "arvTm": "092300",
      "fresRsvPsbCdNm": null,
      "runDt": "20210701",
      "stlbDturDvCd": "",
      "ocurDlayTnum": 0,
      "seatAttCd": "015",
      "rcvdFare": "00000000023800",
      "arvStnConsOrdr": "000020",
      "sprmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
      "rsvWaitPsbCdNm": "-",
      "chtnDvCd": "1",
      "rsvWaitPsbCd": "-2",
      "seatSelect": "",
      "dptStnRunOrdr": "000001",
      "stlbTrnClsfCd": "17",
      "trainDiscGenRt": "0000.00",
      "dptTm": "070000",
      "stmpRsvPsbFlgCd": "YY",
      "trnNstpLeadInfo": "",
      "arvDt": "20210701",
      "gnrmRsvPsbCdNm": "예약하기/좌석선택",
      "gnrmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
      "trnGpCd": "300",
      "sprmRsvPsbCdNm": "예약하기/좌석선택",
      "payTable": "",
      "dptRsStnCd": "0551",
      "ymsAplFlg": "Y",
      "fresOprCno": 0,
      "doReserv": "",
      "timeTable": "",
      "stndRsvPsbCdNm": "-",
      "dptStnConsOrdr": "000001",
      "arvRsStnCd": "0020",
      "dptDt": "20210701",
      "trnNo": "307",
      "arvStnRunOrdr": "000006",
      "trnCpsCd5": "",
      "trnCpsCd3": "",
      "trnCpsCd4": "",
      "trnCpsCd1": "X",
      "trnCpsCd2": ""
    },
    {
      "etcRsvPsbCdNm": "-",
      "rcvdAmt": "00000000052900",
      "sprmRsvPsbStr": "예약가능",
      "trnOrdrNo": 4,
      "gnrmRsvPsbStr": "예약가능",
      "gnrmRsvPsbColor": "#8e1a3cff",
      "runTm": "0240",
      "sprmRsvPsbColor": "#8e1a3cff",
      "arvTm": "094500",
      "fresRsvPsbCdNm": null,
      "runDt": "20210701",
      "stlbDturDvCd": "",
      "ocurDlayTnum": 0,
      "seatAttCd": "015",
      "rcvdFare": "00000000023800",
      "arvStnConsOrdr": "000020",
      "sprmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
      "rsvWaitPsbCdNm": "-",
      "chtnDvCd": "1",
      "rsvWaitPsbCd": "-2",
      "seatSelect": "",
      "dptStnRunOrdr": "000001",
      "stlbTrnClsfCd": "17",
      "trainDiscGenRt": "0000.00",
      "dptTm": "070500",
      "stmpRsvPsbFlgCd": "YY",
      "trnNstpLeadInfo": "",
      "arvDt": "20210701",
      "gnrmRsvPsbCdNm": "예약하기/좌석선택",
      "gnrmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
      "trnGpCd": "300",
      "sprmRsvPsbCdNm": "예약하기/좌석선택",
      "payTable": "",
      "dptRsStnCd": "0551",
      "ymsAplFlg": "Y",
      "fresOprCno": 0,
      "doReserv": "",
      "timeTable": "",
      "stndRsvPsbCdNm": "-",
      "dptStnConsOrdr": "000001",
      "arvRsStnCd": "0020",
      "dptDt": "20210701",
      "trnNo": "309",
      "arvStnRunOrdr": "000009",
      "trnCpsCd5": "",
      "trnCpsCd3": "",
      "trnCpsCd4": "",
      "trnCpsCd1": "X",
      "trnCpsCd2": ""
    },
    {
      "etcRsvPsbCdNm": "-",
      "rcvdAmt": "00000000052900",
      "sprmRsvPsbStr": "예약가능",
      "trnOrdrNo": 5,
      "gnrmRsvPsbStr": "예약가능",
      "gnrmRsvPsbColor": "#8e1a3cff",
      "runTm": "0230",
      "sprmRsvPsbColor": "#8e1a3cff",
      "arvTm": "095500",
      "fresRsvPsbCdNm": null,
      "runDt": "20210701",
      "stlbDturDvCd": "",
      "ocurDlayTnum": 0,
      "seatAttCd": "015",
      "rcvdFare": "00000000023800",
      "arvStnConsOrdr": "000020",
      "sprmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
      "rsvWaitPsbCdNm": "-",
      "chtnDvCd": "1",
      "rsvWaitPsbCd": "-2",
      "seatSelect": "",
      "dptStnRunOrdr": "000001",
      "stlbTrnClsfCd": "17",
      "trainDiscGenRt": "0000.00",
      "dptTm": "072500",
      "stmpRsvPsbFlgCd": "YY",
      "trnNstpLeadInfo": "",
      "arvDt": "20210701",
      "gnrmRsvPsbCdNm": "예약하기/좌석선택",
      "gnrmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
      "trnGpCd": "300",
      "sprmRsvPsbCdNm": "예약하기/좌석선택",
      "payTable": "",
      "dptRsStnCd": "0551",
      "ymsAplFlg": "Y",
      "fresOprCno": 0,
      "doReserv": "",
      "timeTable": "",
      "stndRsvPsbCdNm": "-",
      "dptStnConsOrdr": "000001",
      "arvRsStnCd": "0020",
      "dptDt": "20210701",
      "trnNo": "311",
      "arvStnRunOrdr": "000007",
      "trnCpsCd5": "",
      "trnCpsCd3": "",
      "trnCpsCd4": "",
      "trnCpsCd1": "X",
      "trnCpsCd2": ""
    },
    {
      "etcRsvPsbCdNm": "-",
      "rcvdAmt": "00000000052900",
      "sprmRsvPsbStr": "예약가능",
      "trnOrdrNo": 6,
      "gnrmRsvPsbStr": "예약가능",
      "gnrmRsvPsbColor": "#8e1a3cff",
      "runTm": "0223",
      "sprmRsvPsbColor": "#8e1a3cff",
      "arvTm": "102300",
      "fresRsvPsbCdNm": null,
      "runDt": "20210701",
      "stlbDturDvCd": "",
      "ocurDlayTnum": 0,
      "seatAttCd": "015",
      "rcvdFare": "00000000023800",
      "arvStnConsOrdr": "000020",
      "sprmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
      "rsvWaitPsbCdNm": "-",
      "chtnDvCd": "1",
      "rsvWaitPsbCd": "-2",
      "seatSelect": "",
      "dptStnRunOrdr": "000001",
      "stlbTrnClsfCd": "17",
      "trainDiscGenRt": "0000.00",
      "dptTm": "080000",
      "stmpRsvPsbFlgCd": "YY",
      "trnNstpLeadInfo": "",
      "arvDt": "20210701",
      "gnrmRsvPsbCdNm": "예약하기/좌석선택",
      "gnrmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
      "trnGpCd": "300",
      "sprmRsvPsbCdNm": "예약하기/좌석선택",
      "payTable": "",
      "dptRsStnCd": "0551",
      "ymsAplFlg": "Y",
      "fresOprCno": 0,
      "doReserv": "",
      "timeTable": "",
      "stndRsvPsbCdNm": "-",
      "dptStnConsOrdr": "000001",
      "arvRsStnCd": "0020",
      "dptDt": "20210701",
      "trnNo": "313",
      "arvStnRunOrdr": "000006",
      "trnCpsCd5": "",
      "trnCpsCd3": "",
      "trnCpsCd4": "",
      "trnCpsCd1": "X",
      "trnCpsCd2": ""
    },
    {
      "etcRsvPsbCdNm": "-",
      "rcvdAmt": "00000000052900",
      "sprmRsvPsbStr": "예약가능",
      "trnOrdrNo": 7,
      "gnrmRsvPsbStr": "예약가능",
      "gnrmRsvPsbColor": "#8e1a3cff",
      "runTm": "0245",
      "sprmRsvPsbColor": "#8e1a3cff",
      "arvTm": "105000",
      "fresRsvPsbCdNm": null,
      "runDt": "20210701",
      "stlbDturDvCd": "",
      "ocurDlayTnum": 0,
      "seatAttCd": "015",
      "rcvdFare": "00000000023800",
      "arvStnConsOrdr": "000020",
      "sprmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
      "rsvWaitPsbCdNm": "-",
      "chtnDvCd": "1",
      "rsvWaitPsbCd": "-2",
      "seatSelect": "",
      "dptStnRunOrdr": "000001",
      "stlbTrnClsfCd": "17",
      "trainDiscGenRt": "0000.00",
      "dptTm": "080500",
      "stmpRsvPsbFlgCd": "YY",
      "trnNstpLeadInfo": "",
      "arvDt": "20210701",
      "gnrmRsvPsbCdNm": "예약하기/좌석선택",
      "gnrmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
      "trnGpCd": "300",
      "sprmRsvPsbCdNm": "예약하기/좌석선택",
      "payTable": "",
      "dptRsStnCd": "0551",
      "ymsAplFlg": "Y",
      "fresOprCno": 0,
      "doReserv": "",
      "timeTable": "",
      "stndRsvPsbCdNm": "-",
      "dptStnConsOrdr": "000001",
      "arvRsStnCd": "0020",
      "dptDt": "20210701",
      "trnNo": "315",
      "arvStnRunOrdr": "000010",
      "trnCpsCd5": "",
      "trnCpsCd3": "",
      "trnCpsCd4": "",
      "trnCpsCd1": "X",
      "trnCpsCd2": ""
    },
    {
      "etcRsvPsbCdNm": "-",
      "rcvdAmt": "00000000052900",
      "sprmRsvPsbStr": "예약가능",
      "trnOrdrNo": 8,
      "gnrmRsvPsbStr": "예약가능",
      "gnrmRsvPsbColor": "#8e1a3cff",
      "runTm": "0210",
      "sprmRsvPsbColor": "#8e1a3cff",
      "arvTm": "111000",
      "fresRsvPsbCdNm": null,
      "runDt": "20210701",
      "stlbDturDvCd": "",
      "ocurDlayTnum": 0,
      "seatAttCd": "015",
      "rcvdFare": "00000000023800",
      "arvStnConsOrdr": "000020",
      "sprmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
      "rsvWaitPsbCdNm": "-",
      "chtnDvCd": "1",
      "rsvWaitPsbCd": "-2",
      "seatSelect": "",
      "dptStnRunOrdr": "000001",
      "stlbTrnClsfCd": "17",
      "trainDiscGenRt": "0000.00",
      "dptTm": "090000",
      "stmpRsvPsbFlgCd": "YY",
      "trnNstpLeadInfo": "",
      "arvDt": "20210701",
      "gnrmRsvPsbCdNm": "예약하기/좌석선택",
      "gnrmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
      "trnGpCd": "300",
      "sprmRsvPsbCdNm": "예약하기/좌석선택",
      "payTable": "",
      "dptRsStnCd": "0551",
      "ymsAplFlg": "Y",
      "fresOprCno": 0,
      "doReserv": "",
      "timeTable": "",
      "stndRsvPsbCdNm": "-",
      "dptStnConsOrdr": "000001",
      "arvRsStnCd": "0020",
      "dptDt": "20210701",
      "trnNo": "317",
      "arvStnRunOrdr": "000004",
      "trnCpsCd5": "",
      "trnCpsCd3": "",
      "trnCpsCd4": "",
      "trnCpsCd1": "X",
      "trnCpsCd2": ""
    },
    {
      "etcRsvPsbCdNm": "-",
      "rcvdAmt": "00000000052900",
      "sprmRsvPsbStr": "예약가능",
      "trnOrdrNo": 9,
      "gnrmRsvPsbStr": "예약가능",
      "gnrmRsvPsbColor": "#8e1a3cff",
      "runTm": "0236",
      "sprmRsvPsbColor": "#8e1a3cff",
      "arvTm": "114100",
      "fresRsvPsbCdNm": null,
      "runDt": "20210701",
      "stlbDturDvCd": "",
      "ocurDlayTnum": 0,
      "seatAttCd": "015",
      "rcvdFare": "00000000023800",
      "arvStnConsOrdr": "000020",
      "sprmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
      "rsvWaitPsbCdNm": "-",
      "chtnDvCd": "1",
      "rsvWaitPsbCd": "-2",
      "seatSelect": "",
      "dptStnRunOrdr": "000001",
      "stlbTrnClsfCd": "17",
      "trainDiscGenRt": "0000.00",
      "dptTm": "090500",
      "stmpRsvPsbFlgCd": "YY",
      "trnNstpLeadInfo": "",
      "arvDt": "20210701",
      "gnrmRsvPsbCdNm": "예약하기/좌석선택",
      "gnrmRsvPsbImg": "IMAGE::grd_WF_Ok01.png",
      "trnGpCd": "300",
      "sprmRsvPsbCdNm": "예약하기/좌석선택",
      "payTable": "",
      "dptRsStnCd": "0551",
      "ymsAplFlg": "Y",
      "fresOprCno": 0,
      "doReserv": "",
      "timeTable": "",
      "stndRsvPsbCdNm": "-",
      "dptStnConsOrdr": "000001",
      "arvRsStnCd": "0020",
      "dptDt": "20210701",
      "trnNo": "319",
      "arvStnRunOrdr": "000008",
      "trnCpsCd5": "",
      "trnCpsCd3": "",
      "trnCpsCd4": "",
      "trnCpsCd1": "X",
      "trnCpsCd2": ""
    }
  ]
}
```

</div>
</details>

## 예약

### CURL

```
curl --request POST \
  --url https://app.srail.or.kr/arc/selectListArc05013_n.do \
  --header 'Accept: application/json' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --header 'User-Agent: Mozilla/5.0 (Linux; Android 5.1.1; LGM-V300K Build/N2G47H) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/39.0.0.0 Mobile Safari/537.36SRT-APP-Android V.1.0.6' \
  --cookie 'WMONID=Vt_V1bY1yVP; JSESSIONID_XEBEC=로그인 세션; gs_loginMemNo=2089154494; srail_type8=N; srail_type10=lXiqvq7diQZtYSf%2B9pZGTHm92ZBLUms8eSYc0HQmlrIfuYnWz9taF%2F%2FKBehxqk%2Bnn96EvneEVzxaYFDAV%2B0iSYgGOP1GoSLMrHjrhjWojMOAkOcSbQ5zJBJ8VMvmaVwMWoK90bzZWokxVcCJXbtylW9EgJgsI%2FwCs3VX9ilx9c8%3D' \
  --data reserveType=11 \
  --data jobId=1101 \
  --data jrnyCnt=1 \
  --data jrnyTpCd=11 \
  --data jrnySqno1=001 \
  --data stndFlg=N \
  --data trnGpCd1=300 \
  --data stlbTrnClsfCd1=17 \
  --data dptDt1=20210701 \
  --data dptTm1=053000 \
  --data runDt1=20210701 \
  --data trnNo1=00301 \
  --data dptRsStnCd1=0551 \
  --data 'dptRsStnCdNm1=수서' \
  --data arvRsStnCd1=0020 \
  --data 'arvRsStnCdNm1=부산' \
  --data totPrnb=1 \
  --data psgGridcnt=1 \
  --data psgTpCd1=1 \
  --data psgInfoPerPrnb1=1 \
  --data locSeatAttCd1=000 \
  --data rqSeatAttCd1=015 \
  --data dirSeatAttCd1=009 \
  --data smkSeatAttCd1=000 \
  --data etcSeatAttCd1=000 \
  --data psrmClCd1=1
```

### Parameter

- `stlbTrnClsfCd1`: 열차 코드 ([열차 코드 참고](#코드))
- `dptDt1`: 출발일
- `dptTm1`: 출발시간
- `runDt1`: 운행일
- `trnNo1`: 열차번호
- `dptRsStnCd1`: 출발 기차역 코드 ([열차 역 코드 참고](#코드))
- `dptRsStnCdNm1`: 출발 기차역 명 ([열차 역 코드 참고](#코드))
- `arvRsStnCd1`: 도착 기차역 코드 ([열차 역 코드 참고](#코드))
- `arvRsStnCdNm1`: 도착 기차역 명 ([열차 역 코드 참고](#코드))
- `totPrnb`: 전체 예약 좌석 수
- `psgGridcnt`: 승객 그리드 수(?)
- `psgTpCd`: 승객 유형 ([승객 유형 참고](#코드))
- `psgInfoPerPrnb`: 예약 좌석 수
- `locSeatAttCd`: 좌석 유형 ([자리 코드 참고](#코드))
- `psrmClCd`: 객실 유형 ([객실 유형 참고](#코드))

<details>
<summary>Reponse</summary>
<div>

```
{
  "payListMap": [],
  "reservListMap": [
    {
      "proyStlTgtFlg": "Y",
      "totSeatNum": 1,
      "stlbTrnClsfCd": "17",
      "jrnyTpCd": "11",
      "lumpStlTgtNo": "20210613002217096509",
      "dptTm": "053000",
      "arvRsStnCd": "0020",
      "JRNYLIST_KEY": 0,
      "pnrNo": "320210648921056",
      "dptDt": "20210701",
      "trnNo": "301",
      "arvDt": "20210701",
      "dlayAcptFlg": "N",
      "trnGpCd": "300",
      "arvTm": "080500",
      "dptRsStnCd": "0551"
    }
  ],
  "resultMap": [
    {
      "tmpJobSqno1": 44935,
      "tmpJobSqno2": 0,
      "msgCd": "IRR000018",
      "sprmFare": 0,
      "totRcvdAmt": 51800,
      "jrnyCnt": 1,
      "wctNo": "81301",
      "alertMsg": "",
      "strResult": "SUCC",
      "msgTxt": "결제하지 않으면 예약이 취소됩니다.",
      "uuid": "APP061316101100006210000000000000-",
      "cgPsId": "korail"
    }
  ],
  "commandMap": {
    "reserveType": "11",
    "jobId": "1101",
    "jrnyCnt": "1",
    "jrnyTpCd": "11",
    "jrnySqno1": "001",
    "stndFlg": "N",
    "trnGpCd1": "300",
    "stlbTrnClsfCd1": "17",
    "dptDt1": "20210701",
    "dptTm1": "053000",
    "runDt1": "20210701",
    "trnNo1": "00301",
    "dptRsStnCd1": "0551",
    "dptRsStnCdNm1": "수서",
    "arvRsStnCd1": "0020",
    "arvRsStnCdNm1": "부산",
    "totPrnb": "1",
    "psgGridcnt": "1",
    "psgTpCd1": "1",
    "psgInfoPerPrnb1": "1",
    "locSeatAttCd1": "000",
    "rqSeatAttCd1": "015",
    "dirSeatAttCd1": "009",
    "smkSeatAttCd1": "000",
    "etcSeatAttCd1": "000",
    "psrmClCd1": "1"
  },
  "trainListMap": [
    {
      "rcvdAmt": 51800,
      "scarNo": 2,
      "seatPrc": 52900,
      "psrmClCd": "1",
      "rqSeatAttCd": "015",
      "JRNYLIST_KEY": 0,
      "psgTpCd": "1",
      "SEATLIST_KEY": 0,
      "seatNo": "10A",
      "psgTpDvCd": "1",
      "dcntKndCd": "",
      "dcntAmt": 1100,
      "seatFare": 0
    }
  ]
}
```

</div>
</details>

# 코드

<details>
<summary>열차 역 코드</summary>
<div>

|역이름|코드|
|:--:|:--:|
|수서|0551|
|동탄|0552|
|지제|0553|
|천안아산|0502|
|오송|0297|
|대전|0010|
|공주|0514|
|익산|0030|
|정읍|0033|
|광주송정|0036|
|목포|0041|
|김천구미|0507|
|동대구|0015|
|신경주|0508|
|울산(통도사)|0509|
|부산|0020|

</div>
</details>

<details>
<summary>열차 코드</summary>
<div>

|열차명|코드|
|:--:|:--:|
|KTX|00|
|무궁화|02|
|통근열차|03|
|누리로|04|
|전체|05|
|KTX-산천|07|
|ITX-새마을|08|
|ITX-청춘|09|
|KTX-산천|10|
|SRT|17|

</div>
</details>

<details>
<summary>자리 코드</summary>
<div>

|자리명|코드|
|:--:|:--:|
|일반|000|
|창가|012|
|복도|013|

</div>
</details>

<details>
<summary>승객 유형</summary>
<div>

|유형명|코드|
|:--:|:--:|
|어른/청소년|1|
|어린이|5|
|경로|4|
|장애 1~3급|2|
|장애 4~6급|3|

</div>
</details>

<details>
<summary>객실 유형</summary>
<div>

|유형명|코드|
|:--:|:--:|
|일반실|1|
|특실|2|

</div>
</details>