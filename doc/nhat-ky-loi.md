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
| 1   | PASS |                                          |
| 2   | PASS |                                          |
| 3   | FAIL |                                          |
| 4   | FAIL |                                          |
| 5   | PASS |                                          |

Smoke test khong thu resp_ready = 0 va khong gui yeu cau ke tiep khi bo nhan dang ban.

## Ban 1

- Dong LOI dau tien:
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4):
- Tren dang song: thoi diem, tin hieu sai, gia tri:
- Gia thuyet (dong RTL nao sai, vi sao):
- Xac nhan:

## Ban 2

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 3

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 4

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 5

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Do phu chuc nang

Do phu: backpressure 104, yeu cau phai cho 5213, b[15]=1 157, co so 0 3, 0xFFFF x 0xFFFF 1
