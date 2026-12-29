# Units, Notation, and Core Formulas（單位、符號與核心公式速查表）

這份文件統一整個教材的單位慣例、常見物理公式與數量級自檢值。動手寫程式或設定 solver 前，請先核對這裡的定義。

## 單位慣例

| 物理量 | 慣例與換算 |
|---|---|
| $f,\ g,\ \alpha,\ E_C/h,\ E_J/h,\ E_L/h$ | `GHz`（等價於 `cycles/ns`）； $g$ 表示寫在 $H/h$ 中的 exchange coefficient |
| $H/h$ | `GHz`（能量除以普朗克常數 $h$ ） |
| $H/\hbar$ | `rad/ns`（與 $H/h$ 相差 $2\pi$ 倍；丟進 Schrödinger / Lindblad 方程時務必統一） |
| Time ($t,\ T_1,\ T_\phi,\ T_2,\ \sigma$) | `ns`（注意 $30\ \mu\text{s} = 30000\text{ ns}$ ） |
| Capacitance ($C$) | `fF`（轉 SI 單位需乘以 $10^{-15}\text{ F}$ ） |
| Inductance ($L$) | `nH`（轉 SI 單位需乘以 $10^{-9}\text{ H}$ ） |
| Linewidth ($\Delta f$) | power-Lorentzian 的 FWHM，單位 `GHz`（或 `MHz`） |
| Decay rate ($\kappa$) | energy decay rate，單位 `ns⁻¹`；isolated-mode 慣例下 $\kappa = 2\pi\Delta f$ 、 $Q_L = f_r / \Delta f$ |
| Static ZZ ($\zeta$) | $(E_{11} - E_{10} - E_{01} + E_{00})/h$ ；`GHz` 乘以 $1000$ 換成 `MHz` |

## 核心公式速查

| 關係 | 公式 | 實用數值近似 |
|---|---|---|
| Charging energy | $E_C = \dfrac{e^2}{2 C_\Sigma}$ | $E_C/h\ [\text{GHz}] \approx \dfrac{19.37}{C_\Sigma\ [\text{fF}]}$ |
| Josephson energy | $E_J = \dfrac{\Phi_0 I_c}{2\pi} = \dfrac{(\Phi_0/2\pi)^2}{L_J}$ | $E_J/h\ [\text{GHz}] \approx \dfrac{163.46}{L_J\ [\text{nH}]}$ |
| Inductive energy | $E_L = \dfrac{(\Phi_0/2\pi)^2}{L}$ | $E_L/h\ [\text{GHz}] \approx \dfrac{163.46}{L\ [\text{nH}]}$ |
| Transmon $f_{01}$ （近似） | $f_{01} \approx \dfrac{\sqrt{8 E_J E_C} - E_C}{h}$ | 適用於 $E_J/E_C \gg 1$ |
| Transmon anharmonicity（近似） | $\alpha = f_{12} - f_{01} \approx -\dfrac{E_C}{h}$ | 典型值約 $-200$ 到 $-300\text{ MHz}$ |
| Resonator linewidth / $Q$ | $\kappa = 2\pi\Delta f,\quad Q_L = \dfrac{f_r}{\Delta f},\quad \dfrac{1}{Q_L} = \dfrac{1}{Q_i} + \dfrac{1}{Q_c}$ | 無損 EM 模擬萃取出的是 $Q_c$ |
| Coherence time | $\dfrac{1}{T_2} = \dfrac{1}{2T_1} + \dfrac{1}{T_\phi}$ | 區分 relaxation ($T_1$) 與 pure dephasing ($T_\phi$) |

> 常數記憶法： $\Phi_0 = h/(2e) \approx 2.068 \times 10^{-15}\text{ Wb}$ 。以上近似值僅供數量級檢查（sanity check），精確設計請以對角化結果為準。

## 晶片設計練習（M1–M4）的數量級自檢值

當你的目標是 $E_C/h = 250\text{ MHz}$ 、 $f_{01} = 4\text{ GHz}$ 、 $f_r = 6\text{ GHz}$ 、 $\Delta f = 2\text{ MHz}$ 時，可以先用下面數字判斷自己的模擬有沒有差一個數量級：

- **總電容 $C_\Sigma$**：約 $77.5\text{ fF}$ （若算出幾 fF 或幾百 fF，請立刻檢查節點與單位）。
- **約瑟夫森能量 $E_J/h$ 與電感 $L_J$**：由 $f_{01} \approx \sqrt{8 E_J E_C}/h - E_C/h$ 反推，約 $E_J/h \approx 9.03\text{ GHz}$ 、 $L_J \approx 18.1\text{ nH}$ 。
  - 注意此時 $E_J/E_C \approx 36$ ，在 transmon regime 屬於偏低的邊界，charge dispersion 已值得留意（是很適合跟學長討論的物理問題）。
- **品質因子與衰減率**： $Q_L = f_r / \Delta f = 3000$ ， $\kappa = 2\pi\Delta f \approx 0.0126\text{ ns}^{-1}$ （ $= 12.6\text{ rad}/\mu\text{s}$ ）。

## 常見容易搞混的觀念

1. **能量衰減 vs. 振幅衰減**：對單一 linear mode，energy 以 $e^{-\kappa t}$ 衰減，field amplitude 以 $e^{-\kappa t / 2}$ 衰減，兩者 lifetime 差 2 倍。single-photon loss 的 collapse operator 是 $\sqrt{\kappa}\,\hat{a}$ 。
2. **Maxwell capacitance matrix 的對角項**：對於 floating transmon，必須先定義 differential charge coordinate 與其他節點的 boundary conditions，再計算 effective capacitance；不能隨便拿對角元當成 $C_\Sigma$ 。座標變換也必須同步反映在 Hamiltonian 中。
3. **Duffing transmon 模型的適用範圍**：本教材入門 `QuTiP` 練習（Q1、Q3、Q4）採用 weakly anharmonic Duffing transmon、RWA exchange coupling 與 finite level truncation；此模型不適用於任意 fluxonium 電路、高激發態或遠離 transmon regime 的參數。Q2 的 fluxonium 必須在合適基底下解 $4E_C\hat{n}^2 + \frac{E_L}{2}(\hat{\varphi} - 2\pi f)^2 - E_J\cos\hat{\varphi}$ 。
4. **Eigenenergy spectrum vs. 實驗吸收頻譜**：本教材中的 `spectrum` 指 Hamiltonian eigenenergies 與 transition frequencies；實際實驗的 absorption spectrum 還會受 drive operator、dissipation、initial population 與 selection rules 影響。
5. **最常見的 $2\pi$ 陷阱**：若 Hamiltonian 寫成 $H/h$ （單位 `GHz`），時間演化必須用 $U(t) = e^{-i 2\pi (H/h) t}$ 或直接把矩陣乘上 $2\pi$ 換成 `rad/ns`，否則 Rabi 頻率與時間尺度會差 $2\pi$ 倍。
