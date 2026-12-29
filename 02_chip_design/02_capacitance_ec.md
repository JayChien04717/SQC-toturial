# M2 | Capacitance and $E_C$ （電容矩陣與充電能量）

## 學習資源

1. [4.01 Capacitance matrix and LOM analysis](https://qiskit-community.github.io/qiskit-metal/tut/4-Analysis/4.01-Capacitance-and-LOM.html)：capacitance extraction 與 lumped-element modeling。
2. [4.32 Transmon Analytics](https://qiskit-community.github.io/qiskit-metal/tut/4-Analysis/4.32-Transmon-analytics-HCPB.html)：charging energy 與 transmon 參數估算。

## 練習內容

沿用 [M1 layout](01_layout.md)，將 transmon 的 charging energy 調整到 **$E_C/h = 250\text{ MHz}$**。

1. 萃取出單量子位元系統的 capacitance matrix。清楚辨識各個 nodes、reference ground、矩陣慣例（Maxwell vs. SPICE capacitance matrix）與單位（`fF`）。
2. 計算有效 qubit capacitance $C_\Sigma$ ，需在合適的 boundary conditions 下納入 readout resonator、charge line 與 feedline 的貢獻。
3. 調整 `TransmonCross` 尺寸或 gap 寬度，使 $E_C/h$ 逼近目標值 $250\text{ MHz}$ 。
4. 對調整後的 layout 重新萃取電容矩陣，並檢查數值收斂（mesh convergence）。
5. 保留更新後的 layout，供 [M3 eigenmode](03_eigenmode.md) 調頻率使用。

## 自檢基準（Sanity Check）

- 由 $E_C = e^2 / (2 C_\Sigma)$ 估算： $E_C/h = 250\text{ MHz}$ 對應 **$C_\Sigma \approx 77.5\text{ fF}$**。
- 如果你算出的 $C_\Sigma$ 遠偏離這個數量級，請先檢查矩陣慣例、單位與 ground node 設定。
- 確認你懂 `Maxwell` 矩陣對角元（代表該節點到所有其他導體的總電容）與 `SPICE` / mutual capacitance 定義的差別。

## 交付與自檢清單（Deliverables）

- 萃取出的 capacitance matrix（附清楚的行列標籤與單位）與你如何得到 $C_\Sigma$ 、 $E_C/h$ 的計算式。
- 幾何尺寸 vs. $E_C/h$ 的調整紀錄（至少兩組點，展現調整方向是否符合物理直覺）。
- Mesh 收斂比較表（例如不同 adaptive pass / `% Error` 下的 $C_\Sigma$ 變化）。

## 常見踩坑

- **Junction 處理方式**：在靜電模擬（`Q3D`）中 Josephson junction 通常視為 open（移除電感/金屬橋），因為我們要找的是**電極間的電容**；若忘了關掉金屬橋，island 會直接跟 ground 短路！
- **忽略周邊耦合線的電容**：`readout resonator`、`charge line` 越靠近 island，對 $C_\Sigma$ 的貢獻越大，會拉低 $E_C$ 。
