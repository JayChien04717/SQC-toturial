# M3 | Eigenmodes（本徵模態與頻率調整）

## 學習資源

1. [4.02 Eigenmode and EPR analysis](https://qiskit-community.github.io/qiskit-metal/tut/4-Analysis/4.02-Eigenmode-and-EPR.html)：eigenmodes、電場分佈與 nonlinear quantization（EPR）。
2. [4.32 Transmon Analytics](https://qiskit-community.github.io/qiskit-metal/tut/4-Analysis/4.32-Transmon-analytics-HCPB.html)：估算 transmon transition frequencies。
3. [Metal tutorial index](https://qiskit-community.github.io/qiskit-metal/tut/)：`4.11–4.13` 節（調整 transmon、resonator 與兩者耦合系統）。

## 練習內容

沿用 [M1 layout](01_layout.md) 與 [M2 調整後的 EC/h = 250 MHz](02_capacitance_ec.md)，將 **transmon transition frequency 調到 $f_{01} = 4\text{ GHz}$**、**readout resonator 調到 $f_r = 6\text{ GHz}$**。

1. 定義 Josephson junction 的等效電感 $L_J$ （與 junction capacitance $C_J$ ，若有納入），執行 eigenmode simulation。
2. 根據電場／磁場分佈（field distributions），辨識哪個模態是 **qubit-like mode**、哪個是 **resonator-like mode**（並留意是否有寄生 box / chip mode）。
3. 調整 junction 參數讓 transmon 的 **$f_{01} = 4\text{ GHz}$**。請透過電路分析或 `EPR` 區分**非線性 transition frequency $f_{01}$** 與**線性 eigenmode frequency $f_{\text{lin}}$**（兩者大約差一個 $|\alpha| \approx E_C/h$ ！）。
4. 調整 readout resonator 長度／幾何，讓 resonator 頻率達到 **$f_r = 6\text{ GHz}$**。
5. 檢查 mesh 收斂，並驗證整合後的設計仍維持 $E_C/h = 250\text{ MHz}$ ；若幾何或耦合調整造成偏移，請回頭迭代修正。

## 自檢基準（Sanity Check）

- 由 $f_{01} \approx \sqrt{8 E_J E_C}/h - E_C/h$ 與 $E_C/h = 250\text{ MHz}$ 反推：
  - $E_J/h \approx 9.03\text{ GHz}$ → **$L_J \approx 18.1\text{ nH}$**。
  - 線性 eigenmode frequency 會略高於 $4\text{ GHz}$ （約高出 $E_C/h \approx 250\text{ MHz}$ ，即 $f_{\text{lin}} \approx 4.25\text{ GHz}$ 左右），切勿直接把 `HFSS` eigenmode 結果當成 $f_{01}$ ！
- **延伸思考**：這裡 $E_J/E_C \approx 36$ ，在 transmon regime 偏低一點；你可以查一下這個比值下 charge dispersion 大約有多大。

## 交付與自檢清單（Deliverables）

- Qubit-like mode 與 resonator-like mode 的電場分佈圖（標明各自頻率）。
- 最終使用的 $L_J$ （與 $C_J$ 假設）、線性頻率 vs. EPR / LOM 估算的 $f_{01}$ 、 $\alpha$ ，以及複查後的 $E_C/h$ 。
- 收斂性檢查：不同 pass / mesh 密度下，兩個模態頻率的變化量（通常希望變化遠小於目標誤差）。

## 常見踩坑

- **把線性頻率誤當 $f_{01}$**：`HFSS Eigenmode` 解的是線性化後的 $L_J C_\Sigma$ 諧振，少了 cosine 位能的 $-\frac{1}{24}\hat{\varphi}^4$ 項（也就是 anharmonicity $\alpha \approx -E_C/h$ ）。
- **只看頻率排序不看場型**：調整幾何時兩個模態可能會交換順序，或混入寄生空氣盒（airbox）模態。
