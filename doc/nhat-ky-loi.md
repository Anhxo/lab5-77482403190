# Nhat ky loi Lab 5

## Loi trong rtl/mul16.sv (buoc 2)

- Smoke test (make sim): PASS 206/206.
- tb_mul16 (make sim TB_TOP=tb_mul16), dong LOI dau tien: LOI t=205000: ket qua thu 1 p=0x00000000, mong doi 0x0000008f
- Tren dang song: 13 x 11, canh nhan 35 ns; tai 45 ns, cnt=0, b=0x0000, mplier=0x000b; acc truoc=0x00000000, sau=0x00000000, mong doi=0x0000000d.
- Vi sao smoke test khong thay: giu a, b den khi co ket qua, nen b[cnt] van la bit cua toan hang da nhan.
- Dong RTL sai va cach sua: doi if (b[cnt]) thanh if (mplier[0]); b la cong vao co the doi sau handshake.

## 5 ban RTL cua giang vien

| Ban | Smoke test (make bug N=..) | tb_mul16 (make bug N=.. TB_TOP=tb_mul16) |
|-----|--------------------------------|------------------------------------------|
| 1   | PASS | FAIL |
| 2   | PASS | FAIL |
| 3   | FAIL | FAIL |
| 4   | FAIL | FAIL |
| 5   | PASS | FAIL |

Smoke test khong thu resp_ready = 0 va khong gui yeu cau ke tiep khi bo nhan dang ban.

## Ban 1

- Dong LOI dau tien: LOI A1 t=1475000: dang bi giu ma resp_valid=0, p=0x00000000 (canh truoc p=0x00000000)
- Kiem tra nao bat duoc: A1 (giu resp_valid khi bi backpressure)
- Tren dang song: 1465 ns: state=DONE, resp_valid=1, resp_ready=0, acc=0x00000000. Sau canh nay state=IDLE, resp_valid=0, req_ready=1, trong khi ket qua chua duoc nhan. A1 bao loi o 1475 ns.
- Gia thuyet: FSM roi DONE ma khong cho resp_ready.
- Xac nhan: Dong DONE: state_next = IDLE; thieu if (resp_ready). FAIL: tb_mul16 co 291 loi

## Ban 2

- Dong LOI dau tien: LOI A2 t=205000: req_ready va resp_valid cung bang 1
- Kiem tra nao bat duoc: A2 (req_ready va resp_valid khong dong thoi bang 1)
- Tren dang song: 195 ns: state CALC, cnt=15; sau canh state=DONE, req_ready=1 va resp_valid=1, p=0x0000008f. 205 ns: req_valid=1 va req_ready=1, driver/scoreboard thay handshake nhung FSM dang DONE khong nap 0 x 0.
- Gia thuyet: req_ready duoc bat ca o DONE, thay vi chi IDLE.
- Xac nhan: assign req_ready = (state != CALC); dung phai la (state == IDLE). FAIL: tb_mul16 co 348 loi

## Ban 3

- Dong LOI dau tien: LOI A3 t=195000: do tre 15 chu ky, dac ta la 16
- Kiem tra nao bat duoc: A3 (do tre)
- Tren dang song: Phep 13 x 11 nhan o 35 ns. Tai 185 ns, cnt=14 trong CALC; sau canh state=DONE, cnt=15, resp_valid=1, acc=0x0000008f. Phai tinh them vong cnt=15 va len resp_valid tai 195 ns. A3 bao o 195 ns, do tre 15 thay vi 16. Phep nay van cho tich dung vi bit 15 cua b=0; phep FFFF x FFFF thieu tich rieng bit 15.
- Gia thuyet: Dieu kien roi CALC som mot vong, LAST co the bang W-2.
- Xac nhan: localparam int LAST = W - 2; dung phai W - 1. FAIL: tb_mul16 co 459 loi

## Ban 4

- Dong LOI dau tien: LOI t=385000: ket qua thu 2 p=0x0000008f, mong doi 0x00000000
- Kiem tra nao bat duoc: Scoreboard
- Tren dang song: 215 ns: nhan phep thu 2 a=b=0, state IDLE -> CALC, cnt=0 nhung acc van 0x0000008f (tich 13 x 11 truoc do), thay vi 0. Vi mplier=0, acc giu nguyen; 385 ns nhan p=0x0000008f thay vi 0.
- Gia thuyet: Thieu khoi tao acc khi nap yeu cau moi.
- Xac nhan: Nhanh IDLE && req_valid thieu acc <= '0;. FAIL: tb_mul16 co 307 loi

## Ban 5

- Dong LOI dau tien: LOI A1 t=3845000: dang bi giu ma resp_valid=1, p=0x00000000 (canh truoc p=0x599f047b)
- Kiem tra nao bat duoc: A1 (giu p khi bi backpressure)
- Tren dang song: 3825 ns: vao DONE voi p=0x599f047b. 3835 ns: state=DONE, req_valid=1, req_ready=0, resp_valid=1, resp_ready=0, a=0x1edf, b=0x529a; sau canh acc/p=0x00000000, mplier=0x529a du handshake yeu cau chua xay ra. 3845 ns A1 bao p doi.
- Gia thuyet: Datapath nap yeu cau khi DONE va req_valid=1, du req_ready=0.
- Xac nhan: if (state != CALC && req_valid) cho phep nap trong DONE; dung phai state == IDLE && req_valid. FAIL: tb_mul16 co 148 loi

## Do phu chuc nang

Do phu: backpressure 104, yeu cau phai cho 5213, b[15]=1 157, co so 0 3, 0xFFFF x 0xFFFF 1

Cac moc tren doc truc tiep tu sim/dump.vcd cua tung lan make bug; t trong thong bao LOI tinh theo ps, moc trong ghi chu tinh theo ns. Doi chieu gia tri truoc va sau canh len. Khong sua rtl_loi/.
