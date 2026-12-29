# 02 | Design a Single-Qubit System（單量子位元晶片設計）

這組練習會帶你用 `Qiskit Metal` 設計同一份 `TransmonCross` 系統，並循序完成四個步驟。實作方式請從官方教學自學，再自己決定與調整幾何尺寸與模型參數。

| 練習 | 目標 | 參考數量級（自檢用） | 連結 |
|---|---|---|---|
| M1 | 建立包含 readout resonator、charge line 與 CPW feedline 的 `TransmonCross` layout | — | [Layout](01_layout.md) |
| M2 | 調整幾何讓 charging energy 達到 $E_C/h = 250\text{ MHz}$ | $C_\Sigma \approx 77.5\text{ fF}$ | [Capacitance and EC](02_capacitance_ec.md) |
| M3 | 調整 transmon 至 $f_{01} = 4\text{ GHz}$ 、readout resonator 至 $f_r = 6\text{ GHz}$ | $E_J/h \approx 9.03\text{ GHz}$ 、 $L_J \approx 18.1\text{ nH}$ | [Eigenmodes](03_eigenmode.md) |
| M4 | 調整 readout resonator 的 loaded linewidth 至 $\Delta f = 2\text{ MHz}$ | $Q_L = 3000$ 、 $\kappa \approx 0.0126\text{ ns}^{-1}$ | [Linewidth](04_linewidth.md) |

> 四個練習請**沿用同一份持續演進的 layout**。後面步驟的幾何微調可能會讓前面的參數偏移，所以每次調完都要回頭複查 $E_C$ 、 $f_{01}$ 、 $f_r$ 與 $\Delta f$ 。

執行任何 EM simulation 之前，請先過一遍 [Solver checklist](solver_workflow.md)，確認幾何、材料、ports / nodes、boundary conditions、junction 模型、單位與收斂性。

**重要觀念**：numerical convergence（網格收斂）與 design target proximity（是否逼近目標值）是兩件獨立的事。指導者會依實驗室可用的 solver 精度決定容許誤差；各練習中的收斂檢查是起點。
