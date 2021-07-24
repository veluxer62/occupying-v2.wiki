# API 요청 전문

## 로그인

### CURL

```
curl --request POST \
  --url https://smart.letskorail.com/classes/com.korail.mobile.login.Login \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --cookie 'WMONID=sg_b3c9Cew0; JSESSIONID=O0p7XUmrOf1CVC95KqkUpHEVbcpZW1zkg0sfvOifa01MSI2lJnPlxAv6UQi6eYD7' \
  --data Device=AD \
  --data txtInputFlg=2 \
  --data txtMemberNo=아이디 \
  --data 'txtPwd=비밀번호'
```

### Parameter

- `txtInputFlg`: 로그인 코드 ([로그인 코드 참고](#코드))
- `txtMemberNo`: 로그인 아이디
- `txtPwd`: 로그인 비밀번호

<details>
<summary>Reponse</summary>
<div>

#### 로그인 성공

```
{
  "Key": "key1234",
  "strDiscCouponFlg": "N",
  "encryptMbCrdNo": "ABCD",
  "encryptHMbCrdNo": "ABCD",
  "encryptCustNo": "ABCD",
  "strLognTpCd4": "N",
  "strPrsCnqeMsgCd": "",
  "strCustMgSrtCd": "P",
  "strDiscCrdReisuFlg": "N",
  "strCustSrtCd": "210",
  "strGoffStnNm": "부산",
  "strHdcpFlg": "F",
  "strBtdt": "19000101",
  "h_msg_cd": "IRZ000001",
  "strResult": "SUCC",
  "strEvtTgtFlg": "S",
  "strEmailAdr": "test@gmail.com",
  "strSexDvCd": "M",
  "strLognTpCd3": "N",
  "strCustLeadFlgNm": "",
  "h_msg_txt": "정상적으로 조회 되었습니다.",
  "strAthnFlg": "N",
  "strMbCrdNo": "1234567890",
  "notiTpCd": "",
  "dlayDscpInfo": "N",
  "strLognTpCd1": "N",
  "strCustLeadFlg": "",
  "strAthnFlg2": "F",
  "strSubtDcsClCd": "",
  "strAbrdStnCd": "0001",
  "strCpNo": "01011112222",
  "strCustNo": "RA1234567890",
  "strCustDvCd": "B",
  "strLognTpCd2": "N",
  "strCustNm": "홍길동",
  "strAthnFlg5": "Y",
  "strCustClCd": "F",
  "strHdcpTpCd": "",
  "strYouthAgrFlg": "6",
  "strHdcpTpCdNm": "",
  "strAbrdStnNm": "서울",
  "strGoffStnCd": "0020"
}
```

#### 로그인 실패

로그인 실패 시 `strResult`와 `h_msg_txt`를 확인한다.

```
{
  "h_msg_txt": "로그인 정보를 다시 확인하세요.\n코레일 멤버십에 등록되지 않은 정보이거나 회원번호(이메일/휴대전화) 또는 비밀번호를 잘못 입력하셨습니다.\n비밀번호는 연속 5회 틀리면 이용이 불가하니 주의 바랍니다.",
  "h_msg_cd": "WRC000391",
  "strResult": "SUCC"
}
```
</div>
</details>

## 로그아웃

### CURL

```
curl --request GET \
  --url https://smart.letskorail.com/classes/com.korail.mobile.common.Logout \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --cookie 'WMONID=sg_b3c9Cew0; JSESSIONID=1PJBrKSy1Qwunl821RdNBHkD1WIozjjiggAXtOir6FtDn06IJ3V3hNcf6qkXXG86'
```

## 열차조회

### CURL

```
curl --request POST \
  --url https://smart.letskorail.com/classes/com.korail.mobile.seatMovie.ScheduleView \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --cookie 'WMONID=sg_b3c9Cew0; JSESSIONID=1PJBrKSy1Qwunl821RdNBHkD1WIozjjiggAXtOir6FtDn06IJ3V3hNcf6qkXXG86' \
  --data Device=AD \
  --data Version=190617001 \
  --data radJobId=1 \
  --data selGoTrain=00 \
  --data txtCardPsgCnt=0 \
  --data txtGdNo= \
  --data txtGoAbrdDt=20210701 \
  --data txtGoHour=070000 \
  --data 'txtGoStart=서울' \
  --data 'txtGoEnd=부산' \
  --data txtJobDv= \
  --data txtMenuId=11 \
  --data txtPsgFlg_1=1 \
  --data txtPsgFlg_2=0 \
  --data txtPsgFlg_3=0 \
  --data txtPsgFlg_4=0 \
  --data txtPsgFlg_5=0 \
  --data txtSeatAttCd_2=000 \
  --data txtSeatAttCd_3=000 \
  --data txtSeatAttCd_4=015 \
  --data txtTrnGpCd=
```

### Parameter

- `txtGoAbrdDt`: 출발일
- `txtGoHour`: 출발시간
- `txtGoEnd`: 도착지명 ([열차 역 코드 참고](#코드))
- `txtGoStart`: 출발지명 ([열차 역 코드 참고](#코드))

<details>
<summary>Reponse</summary>
<div>

```
{
  "h_msg_cd": "IRG000000",
  "h_msg_txt": "정상처리되었습니다",
  "strJobId": "1",
  "h_menu_id": "11",
  "h_gd_no": "",
  "h_seat_cnt_first": "0001",
  "h_seat_cnt_second": "0000",
  "h_next_pg_flg": "Y",
  "txtGoHour_first": "",
  "h_rslt_cnt": "10",
  "h_agree_txt": "",
  "trn_infos": {
    "trn_info": [
      {
        "h_trn_seq": "000",
        "h_chg_trn_dv_cd": "1",
        "h_chg_trn_dv_nm": "직통",
        "h_chg_trn_seq": "1",
        "h_dpt_rs_stn_cd": "0001",
        "h_dpt_rs_stn_nm": "서울",
        "h_arv_rs_stn_cd": "0020",
        "h_arv_rs_stn_nm": "부산",
        "h_trn_no": "009",
        "h_trn_no_qb": "009",
        "h_yms_apl_flg": "Y",
        "h_trn_gp_cd": "100",
        "h_trn_clsf_cd": "00",
        "h_run_dt": "20210701",
        "h_dpt_dt": "20210701",
        "h_dpt_tm": "070000",
        "h_dpt_tm_qb": "07:00",
        "h_arv_dt": "20210701",
        "h_arv_tm": "093800",
        "h_arv_tm_qb": "09:38",
        "h_expct_dlay_hr": "000000",
        "h_rsv_wait_ps_cnt": "0278",
        "h_dtour_flg": "",
        "h_dtour_txt": "-",
        "h_std_rest_seat_cnt": "",
        "h_fst_rest_seat_cnt": "",
        "h_car_tp_cd": "",
        "h_car_tp_nm": "",
        "h_trn_cps_cd1": "X",
        "h_trn_cps_nm1": "전동휠체어석",
        "h_trn_cps_cd2": "27",
        "h_trn_cps_nm2": "가족석",
        "h_trn_cps_cd3": "",
        "h_trn_cps_nm3": "",
        "h_trn_cps_cd4": "",
        "h_trn_cps_nm4": "",
        "h_trn_cps_cd5": "",
        "h_trn_cps_nm5": "",
        "h_train_disc_rt": "",
        "h_wait_rsv_flg": "-2",
        "h_rd_cnd_disc_no": "",
        "h_rd_cnd_disc_nm": "",
        "h_spe_rsv_cd": "11",
        "h_spe_rsv_cd2": "39",
        "h_spe_rsv_nm": "좌석많음",
        "h_spe_disc_rt": "0",
        "h_spe_seat_map_flg": "Y",
        "h_spe_psrm_cl_nm": "특실",
        "h_gen_rsv_cd": "11",
        "h_gen_rsv_cd2": "39",
        "h_gen_rsv_nm": "좌석많음",
        "h_gen_disc_rt": "0",
        "h_gen_seat_map_flg": "Y",
        "h_gen_psrm_cl_nm": "일반실",
        "h_stnd_rsv_cd": "00",
        "h_stnd_rsv_nm": "-",
        "h_free_rsv_cd": "01",
        "h_free_rsv_nm": "역발매중\n(3량)",
        "h_free_sracar_cnt": "003",
        "h_train_disc_gen_rt": "-005.00",
        "h_run_tm": "0238",
        "h_rd_add_info": "00",
        "h_nonstop_msg": "",
        "h_nonstop_msg_txt": "",
        "h_rd_seat_map_flg": "YY",
        "h_dpt_stn_cons_ordr": "000007",
        "h_arv_stn_cons_ordr": "000030",
        "h_dpt_stn_run_ordr": "000001",
        "h_arv_stn_run_ordr": "000008",
        "h_seat_att_cd": "015",
        "h_rcvd_amt": "00000000059800",
        "h_rcvd_fare": "00000000023900",
        "h_cnec_trfc_psb_flg": "",
        "h_cnec_trfc_nd_hm": "",
        "h_cnec_trfc_rcvd_prc": "00000000000000",
        "h_rsv_psb_flg": "Y",
        "h_rsv_psb_nm": "59,800원\n5%적립",
        "h_stn_sale_flg": "N",
        "h_stn_sale_txt": "자유석 또는 입석은\n역에서 구입할 수 있습니다.",
        "h_info_txt": "선택하신 열차는 다른 열차에 비해 정차역 수가 적어 가격이 최대 0.6% 높습니다.\n\n계속 진행하시겠습니까?",
        "h_trn_clsf_nm": "KTX",
        "h_trn_gp_nm": "KTX"
      }
    ]
  },
  "h_notice_msg": "",
  "strResult": "SUCC"
}
```

</div>
</details>

## 예약

### CURL

```
curl --request POST \
  --url https://smart.letskorail.com/classes/com.korail.mobile.certification.TicketReservation \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --cookie 'WMONID=sg_b3c9Cew0; JSESSIONID=1PJBrKSy1Qwunl821RdNBHkD1WIozjjiggAXtOir6FtDn06IJ3V3hNcf6qkXXG86' \
  --data Device=AD \
  --data txtSeatAttCd1=000 \
  --data txtSeatAttCd2=000 \
  --data txtSeatAttCd3=000 \
  --data txtSeatAttCd4=015 \
  --data txtSeatAttCd5=000 \
  --data txtStndFlg=N \
  --data txtJrnyCnt=1 \
  --data txtJrnySqno1=001 \
  --data txtJrnyTpCd1=11 \
  --data txtTotPsgCnt=1 \
  --data txtDptRsStnCd1=0001 \
  --data txtDptDt1=20210701 \
  --data txtDptTm1=070000 \
  --data txtArvRsStnCd1=0020 \
  --data txtTrnNo1=009 \
  --data txtTrnClsfCd1=00 \
  --data txtPsrmClCd1=1 \
  --data txtTrnGpCd1=100 \
  --data txtPsgTpCd1=1 \
  --data txtDiscKndCd1=000 \
  --data txtCompaCnt1=1 \
  --data txtCardCode_1= \
  --data txtCardNo_1= \
  --data txtCardPw_1= \
  --data key=로그인KEY
```

### Parameter

- `txtDptRsStnCd1`: 출발역 코드 ([열차 역 코드 참고](#코드))
- `txtDptDt1`: 출발일
- `txtDptTm1`: 출발시간
- `txtArvRsStnCd1`: 도착역 코드 ([열차 역 코드 참고](#코드))
- `txtTrnNo1`: 열차번호
- `key`: 로그인 키

<details>
<summary>Reponse</summary>
<div>

### 예약성공

```
{
  "h_seat_att_disc_flg": "",
  "h_fmly_info_cfm_flg": "",
  "jrny_infos": {
    "jrny_info": [
      {
        "h_arv_rs_stn_cd": "0020",
        "h_trn_clsf_nm": "KTX",
        "h_dpt_rs_stn_nm": "서울",
        "h_jrny_tp_cd": "11",
        "h_trn_no": "009",
        "seat_infos": {
          "seat_info": [
            {
              "h_dcnt_reld_no": "",
              "h_etc_seat_att_cd": "",
              "h_srcar_no": "0010",
              "h_smk_seat_att_cd": "",
              "h_dir_seat_att_cd": "009",
              "h_dcnt_knd_cd2": "000",
              "h_cert_no": "",
              "h_rcvd_amt": "00000059800",
              "h_psrm_cl_nm": "일반실",
              "h_seat_att_cd_2": "009",
              "h_dcnt_knd_cd1_nm": "",
              "h_cert_dv_cd": "",
              "h_psrm_cl_cd": "1",
              "h_seat_no": "11A",
              "h_dcnt_knd_cd2_nm": "",
              "h_rq_seat_att_cd": "015",
              "h_sgr_nm": "",
              "h_dcnt_knd_cd1": "000",
              "h_seat_fare": "00000000000000",
              "h_loc_seat_att_cd": "012",
              "h_movie_psrm_flg": "",
              "h_disc_card_knd": "",
              "h_seat_prc": "00000000059800",
              "h_dcnt_knd_cd_nm1": "",
              "h_cont_seat_cnt": "0001",
              "h_frbs_cd": "",
              "h_tot_disc_amt": "00000000000",
              "h_disc_card_re_cnt": "000000000",
              "h_dcnt_knd_cd_nm2": "",
              "h_psg_tp_cd": "1",
              "h_bkcls_cd": "",
              "h_disc_card_use_cnt": "000000000"
            }
          ]
        },
        "h_dpt_dt": "20210701",
        "h_tot_stnd_cnt": "00000",
        "h_arv_tm": "093800",
        "h_ob_flg": "",
        "h_dpt_rs_stn_cd": "0001",
        "h_dpt_tm": "070000",
        "h_trn_clsf_cd": "00",
        "h_tot_seat_cnt": "00001",
        "h_fres_cnt": "00000",
        "h_arv_rs_stn_nm": "부산",
        "h_trn_gp_cd": "100",
        "h_seat_cnt": "000001"
      }
    ]
  },
  "h_pay_cnt": "000",
  "h_jrny_cnt": "0001",
  "h_msg_txt3": "",
  "h_msg_cd": "IRR000000",
  "h_lunchbox_chg_flg": "",
  "h_pay_limit_msg": "20분 이내 결제하셔야 승차권 구매가 완료됩니다.",
  "h_msg_txt2": "",
  "h_tmp_job_sqno1": "12345",
  "strResult": "SUCC",
  "psgDiscAdd_infos": {
    "psgDiscAdd_info": []
  },
  "h_tot_rcvd_amt": "0000000000059800",
  "h_dlay_apv_txt": "",
  "h_msg_txt": "결제하지 않으면 예약이 취소됩니다.\n\n1.승차권 반환수수료는 다음과 같습니다.\n\n- 출발당일 ~1시간전 : 400원\n- 1시간~출발시간전 : 10%\n* 열차출발시각 이후에는 역창구에서 반환하셔야 합니다.\n* 도착역 도착후에는 반환되지 않습니다.\n\n2. 레츠코레일에서 구입한 승차권을 역 창구에서 변경 시 할인이 취소될 수 있습니다.\n\n3. 할인 승차권의 할인율은 별도 공지없이 변경될 수 있습니다.\n\n4. 열차정보, 구입기간, 매수 금액, 주의사항 등을 최종 확인하였습니다.\n1. 스마트폰 승차권은 승차권을 발권한 스마트폰에서만 확인할 수 있습니다.\n\n2. 캡처 사진 등 정당한 승차권을 소지하지 않고 열차를 이용하는 경우, 부가운임을 징수합니다.\n※ 정당승차권에는 코레일 로고가 흐르고 있습니다.",
  "h_guide": "※ 인터넷특가할인은 인터넷 또는 코레일톡에서만 할인이 적용되며, 예약 즉시 결제·발권하셔야 합니다.\n할인승차권을 역 창구에서 변경 시 할인이 취소될 수 있습니다.\n\n와이파이(WiFi) 서비스는 KTX에서 이용하실 수 있습니다.",
  "h_pre_stl_tgt_flg": "Y",
  "h_ntisu_lmt": "20분 이내 결제하셔야 승차권 구매가 완료됩니다.",
  "h_dlay_apv_flg": "",
  "h_msg_txt4": "",
  "h_disc_cnt": "0000",
  "h_disc_crd_reisu_flg": "",
  "h_ntisu_lmt_tm": "233020",
  "h_table_flg": "",
  "h_ntisu_lmt_dt": "20210627",
  "h_tmp_job_sqno2": "000000",
  "h_psg_cnt": "0001",
  "h_add_srv_flg": "Y",
  "psg_infos": {
    "psg_info": [
      {
        "h_dcsp_no": "",
        "h_psg_tp_cd": "1",
        "h_dcnt_knd_cd2": "",
        "h_dcnt_knd_cd": "",
        "h_dcsp_no2": "",
        "h_psg_info_per_prnb": "0001"
      }
    ]
  },
  "h_msg_mndry": "",
  "h_wct_no": "11223",
  "h_pnr_no": "12345",
  "h_msg_txt5": "결제하지 않으면 예약이 취소됩니다.\n\n1.승차권 반환수수료는 다음과 같습니다.\n\n- 출발당일 ~1시간전 : 400원\n- 1시간~출발시간전 : 10%\n* 열차출발시각 이후에는 역창구에서 반환하셔야 합니다.\n* 도착역 도착후에는 반환되지 않습니다.\n\n2. 레츠코레일에서 구입한 승차권을 역 창구에서 변경 시 할인이 취소될 수 있습니다.\n\n3. 할인 승차권의 할인율은 별도 공지없이 변경될 수 있습니다.\n\n4. 열차정보, 구입기간, 매수 금액, 주의사항 등을 최종 확인하였습니다.\n1. 스마트폰 승차권은 승차권을 발권한 스마트폰에서만 확인할 수 있습니다.\n\n2. 캡처 사진 등 정당한 승차권을 소지하지 않고 열차를 이용하는 경우, 부가운임을 징수합니다.\n※ 정당승차권에는 코레일 로고가 흐르고 있습니다.",
  "h_acnt_apv_no": "00000000000"
}
```

### 로그인 되지 않음

```
{
  "h_msg_txt": "로그아웃되었습니다. 다시 로그인하여 주십시오.",
  "h_msg_cd": "P058",
  "strResult": "FAIL"
}
```

</div>
</details>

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

<details>
<summary>로그인 코드</summary>
<div>

|유형명|코드|
|:--:|:--:|
|맴버쉽|2|
|전화번호|4|
|이메일|5|

</div>
</details>