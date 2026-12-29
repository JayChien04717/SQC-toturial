# M4 | $S_{21}$ and Linewidth（穿透參數與線寬調整）

## 學習資源

1. [4.03 Impedance, admittance and scattering](https://qiskit-community.github.io/qiskit-metal/tut/4-Analysis/4.03-Impedance.html)：driven simulations、ports 與 frequency sweeps。
2. [4.17 S21 simulation and fitting](https://qiskit-community.github.io/qiskit-metal/tut/4-Analysis/4.17-Fit-S21-of-Hanger-Resonator-Geometry.html)：hanger-resonator transmission 與複數 $S_{21}$ fitting。

## 練習內容

沿用 [M3](03_eigenmode.md) 已調好頻率的系統，將 **readout resonator 的 loaded linewidth 調到 $\Delta f = 2\text{ MHz}$**。

1. 定義 feedline 的 input/output ports 與 charge line 的 termination，在 $6\text{ GHz}$ 附近執行 $S_{21}$ 複數頻率掃描。
2. 使用**複數 $S_{21}$ fitting**（而不是只 fit 振幅）萃取 resonance frequency $f_r$ 、linewidth $\Delta f$ 與 quality factor $Q$ 。本教材定義 $\Delta f$ 為 isolated-mode power-Lorentzian 的 **FWHM**。
3. 調整 resonator–feedline 的 coupling gap 或 coupling length，讓 linewidth 達到 **$2\text{ MHz}$**。
4. 檢查 frequency-sweep 解析度、mesh 收斂性，以及 fitting residuals（殘差）。
5. 驗證調整後的系統仍維持 $f_r = 6\text{ GHz}$ 、 $f_{01} = 4\text{ GHz}$ 與 $E_C/h = 250\text{ MHz}$ ；若產生明顯偏移，請回頭微調。

## 自檢基準（Sanity Check）與 $Q$ 值定義

- $f_r = 6\text{ GHz}$ 、 $\Delta f = 2\text{ MHz}$ 對應：
  - **$Q_L = f_r / \Delta f = 3000$**
  - **$\kappa = 2\pi\Delta f \approx 0.0126\text{ ns}^{-1}$**（ $= 12.6\text{ rad}/\mu\text{s}$ ）
- **留意 $Q_L$ 、 $Q_i$ 、 $Q_c$ 的差別**：在**無損（lossless）的 EM 模擬**中（沒有介電損耗與表面損耗），理論上 $Q_i \to \infty$ ，因此萃取出來的線寬主要由對 feedline（與外部端口）的耦合 $Q_c$ 決定（若有加上 `50 Ω` 損耗或 charge-line 洩漏，則會反映在總 $Q_L$ 中）。
- **Hanger（notch）resonator 的細節**：impedance mismatch 造成的不對稱 Fano 曲線需要複數圓擬合（如 circle fit / diameter correction method）才能正確分離 $Q_c$ 與 $Q_i$ ，單純看 `|S21|` 凹陷深度容易估錯線寬。

$$
\frac{1}{Q_L} = \frac{1}{Q_i} + \frac{1}{Q_c}
$$

## 交付與自檢清單（Deliverables）

- 複數 $S_{21}$ 的實部／虛部（或 Smith / complex plane 圓圖）與 $|S_{21}|$ 、phase 圖，疊上 fitting 曲線與 residuals。
- 寫明萃取出的 $f_r$ 、 $\Delta f$ 、 $Q_L$ 、 $Q_c$ 、 $Q_i$ （註明你的模擬是否 lossless 及使用的 fitting model）。
- Sweep 解析度測試（例如線寬內至少包含足夠的頻率點，避免因為掃描步長太粗而誤估 $\Delta f$ ）。

## 常見踩坑

- **頻率點太少**：如果 sweep step 接近 $2\text{ MHz}$ ，resonance dip 根本掃不出來或 fitting 嚴重失真；建議在 resonance 附近使用足夠細的 interpolating / discrete sweep（例如 span 約 $10\text{–}20\,\Delta f$ ）。
- **混淆 amplitude FWHM 與 power FWHM**：請務必確認你的 $\Delta f$ 是 $|S_{21}|^2$ 的 `-3 dB` 寬度（與 `units.md` 一致）。
- **Charge line 忘記給 termination**：若 charge line port 沒設定合適的邊界／阻抗，可能引入非預期的額外損耗或寄生諧振。
