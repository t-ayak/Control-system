# Control System - MATLAB Code Reference

## 基本テンプレート

### システムの定義
```matlab
clc; clear; close all;
s = tf('s');

% mass-spring-damper: m*s^2 + b*s + k
% m=2, b=3, k=2 の場合
P = 1/(2*s^2 + 3*s + 2);

% 直接与えられた伝達関数の場合
% G(s) = 2/(2s+3)
G = 2/(2*s + 3);
```

---

## P制御

```matlab
clc; clear; close all;
s = tf('s');
P = 1/(2*s^2 + 3*s + 2);  % システム

Kp = 10;
C = pid(Kp);               % P制御のみ
T = feedback(C*P, 1);
step(T)
stepinfo(T)
```

---

## PI制御

```matlab
clc; clear; close all;
s = tf('s');
P = 1/(2*s^2 + 3*s + 2);

Kp = 5;
Ki = 10;
C = pid(Kp, Ki);           % PI制御（Kd省略=0）
T = feedback(C*P, 1);
step(T)
stepinfo(T)
```

---

## PD制御

```matlab
clc; clear; close all;
s = tf('s');
P = 1/(2*s^2 + 3*s + 2);

Kp = 5;
Kd = 10;
C = pid(Kp, 0, Kd);        % PD制御（Ki=0）
T = feedback(C*P, 1);
step(T)
stepinfo(T)
```

---

## PID制御

```matlab
clc; clear; close all;
s = tf('s');
P = 1/(2*s^2 + 3*s + 2);

Kp = 5;
Ki = 5;
Kd = 10;
C = pid(Kp, Ki, Kd);       % PID制御
T = feedback(C*P, 1);
step(T)
stepinfo(T)
```

---

## pidTuner（自動チューニング）

```matlab
clc; clear; close all;
s = tf('s');
P = 1/(2*s^2 + 3*s + 2);

pidTuner(P, 'pid')         % GUIで自動チューニング
```

---

## ブロック線図（ネスト版：内側から外側へ）

```matlab
clc; clear; close all;
s = tf('s');

G1 = 1/2;
G2 = 10/(s+1);
G3 = 1/(s+1);
G4 = 1/(s^2);   % G3と並列のブロック
H1 = 2/s;       % 内側フィードバック

% ステップ1: 内側ループを先に閉じる
inner = feedback(G2, H1);

% ステップ2: G3とG4が並列
G34 = parallel(G3, G4);

% ステップ3: 全部直列につなぐ
G_forward = series(series(G1, inner), G34);

% ステップ4: 外側フィードバック（ブロックなし=1）
T = feedback(G_forward, 1);

tf(T)   % 伝達関数を表示
```

**ポイント：**
- 直列 → `series(A, B)`
- 並列 → `parallel(A, B)`
- ループ → `feedback(G, H)`
- フィードバックにブロックがない → `feedback(G, 1)`
- **必ず内側から外側の順番で解く**

---

## ブロック線図（シンプル版）

```matlab
clc; clear; close all;
s = tf('s');

G1 = 1/s;
G2 = 1/(s+1);
H  = 1;

% 直列接続
G_series = series(G1, G2);

% フィードバック閉ループ（デフォルト：マイナスフィードバック）
T = feedback(G_series, H);

% プラスフィードバックの場合
% T = feedback(G_series, H, +1);

tf(T)   % 伝達関数を表示
step(T)
```

---

## ブロック線図（複雑版：sumblk + connect）

```matlab
clc; clear; close all;
s = tf('s');

G1 = 1/s;
G2 = 10/(s+1);
G3 = 1/(s+1);
H1 = 2/s;

% 足し算・引き算の〇を定義
Sum1 = sumblk('e = r - y');     % マイナスフィードバック
Sum2 = sumblk('u = u1 + u2');   % 足し算

% 入出力の名前をつける
G1.u = 'r';   G1.y = 'u1';
G2.u = 'e';   G2.y = 'u2';
G3.u = 'u';   G3.y = 'y';
H1.u = 'y';   H1.y = 'yH';

% 全部つなぐ（入力='r', 出力='y'）
T = connect(G1, G2, G3, H1, Sum1, Sum2, 'r', 'y');
tf(T)
step(T)
```

---

## Kp/Ki/Kdの効果まとめ

| パラメータ | 立上り時間 | オーバーシュート | 整定時間 | 定常偏差 |
|---|---|---|---|---|
| Kp ↑ | 短縮 | 増加 | 小変化 | 減少 |
| Ki ↑ | 短縮 | 増加 | 増加 | **消える** |
| Kd ↑ | 小変化 | **減少** | 減少 | 変化なし |

## PID設計の手順
1. Kp追加 → 立上り時間を改善
2. Kd追加 → オーバーシュートを抑える
3. Ki追加 → 定常偏差をゼロにする
4. `stepinfo(T)` で確認して調整

## stepinfo の読み方
- `RiseTime` = 立上り時間（Rise time）
- `SettlingTime` = 整定時間（Settling time）
- `Overshoot` = オーバーシュート（%）
- `Peak` = 最大値
