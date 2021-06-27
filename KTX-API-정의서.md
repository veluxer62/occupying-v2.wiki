# API 요청 전문

## 로그인

### CURL

```

```

### Parameter

- `srchDvNm`: 로그인 아이디
- `hmpgPwdCphd`: 로그인 비밀번호

<details>
<summary>Reponse</summary>
<div>

#### 로그인 성공

```

```

#### 로그인 실패

로그인 실패 시 `strResult`와 `MSG`를 확인한다.

```

```
</div>
</details>

## 로그아웃

### CURL

```
```

<details>
<summary>Reponse</summary>
<div>

```

```

</div>
</details>

## 열차조회

### CURL

```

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

```

</div>
</details>

## 예약

### CURL

```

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

```

</div>
</details>

# 코드

<details>
<summary>열차 역 코드</summary>
<div>

|역이름|코드|
|:--:|:--:|
|서울|0001|
|용산|0104|
|검암|0918|
|영등포|0002|
|광명|0501|
|수원|0003|
|천안아산|0502|
|오송|0297|
|대전|0010|
|서대전|0025|
|김천구미|0507|
|동대구|0015|
|포항|0515|
|밀양|0017|
|구포|0019|
|부산|0020|
|신경주|0508|
|울산|0509|
|진주|0063|
|마산|0059|
|창원|0057|
|창원중앙|0512|
|진영|0056|
|경산|0024|
|논산|0027|
|공주|0514|
|익산|0030|
|정읍|0033|
|광주송정|0036|
|나주|0037|
|목포|0041|
|전주|0045|
|남원|0048|
|순천|0051|
|여수|0053|
|청량리|0090|
|강릉|0115|
|행신|0390|
|계룡|0218|
|여천|0139|
|구례구|0050|
|곡성|0049|
|진부|0519|
|평창|0518|
|동해|0113|

</div>
</details>

<details>
<summary>열차 코드</summary>
<div>

|열차명|코드|
|:--:|:--:|
|KTX|00|
|새마을|01|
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