# SQC-toturial

這是一份面向新進碩士生的 superconducting quantum circuits 入門教材，涵蓋 paper reading、使用 `Qiskit Metal` 的 chip design、使用 `QuTiP` 與 `scqubits` 的 numerical simulation，以及使用 `QICK` 的 qubit measurement。

本教材的定位是提供**學習路徑、官方資源索引、關鍵公式與練習題**。實作細節請依官方文件自學並自行完成程式與模擬，不直接提供現成解答。

## Learning Tracks

| Track | 主題 | 入口 |
|---|---|---|
| Paper reading | 研究問題、物理模型、關鍵圖表與討論（內容由指導者安排） | [Paper reading](01_paper_reading/README.md) |
| Chip design | 單一 `TransmonCross` 系統： $E_C/h = 250\text{ MHz}$ 、 $f_{01} = 4\text{ GHz}$ 、 $f_r = 6\text{ GHz}$ 、loaded linewidth $\Delta f = 2\text{ MHz}$ | [Chip design](02_chip_design/README.md) |
| Numerical simulation | transmon 與 fluxonium spectrum、charge / phase matrix elements、static ZZ 與 time-domain pulse | [Numerical simulation](03_numerical_simulation/README.md) |
| Qubit measurement | FPGA pulse control、readout acquisition 與實驗室腳本（暫維持原英文版） | [QICK](04_qick/README.md) |

## 建議學習順序

1. 依 [Preparation](00_setup/README.md) 的指引，自行用 `conda` 建立環境、確認套件版本與 `Git LFS` 狀態，並熟讀 [Units and conventions](00_setup/units.md)。
2. 依 [Paper reading](01_paper_reading/README.md) 的建議順序，先讀 *A Quantum Engineer's Guide to Superconducting Qubits*，再讀 Long Nguyen 與 Leon Ding 的論文。
3. 設計一組包含 readout resonator、charge line 與 CPW feedline 的 `TransmonCross` 系統，沿用同一份 layout 完成 `M1 → M2 → M3 → M4`（layout → $E_C$ → eigenmode → linewidth）。
4. 完成數值模擬練習 `Q1 → Q4`：從雙 transmon spectrum、fluxonium flux sweep 到 static ZZ 與 time-domain pulse。
5. 進入實驗室量測階段時，再參閱 [FPGA and QICK](04_qick/README.md) 學習 pulse sequence 與 readout acquisition。

## 建議進度表

| Session | 主題 | 重點 |
|---|---|---|
| 1 | Paper reading 與先備知識 | 研究問題、符號慣例與模型假設 |
| 2 | `Qiskit Metal` layout（M1） | components、尺寸、pins 與 routing |
| 3 | Capacitance 與 $E_C$ （M2） | nodes、boundary conditions 與收斂性 |
| 4 | Eigenmodes（M3） | 場分佈、mode 辨識與頻率調整 |
| 5 | $S_{21}$ 與 linewidth（M4） | 複數資料、fitting 與誤差來源 |
| 6 | Transmon / Fluxonium spectrum 與 ZZ（Q1–Q3） | flux sweep、matrix elements 與 conditional shift |
| 7 | Time-domain pulses（Q4） | pulse calibration、population 與 leakage |

建議每次預留約 2–3 小時（不含自主閱讀與電磁模擬計算時間），並依學弟的先備基礎彈性調整節奏。

## 資料夾結構

- `00_setup`：先備知識、`conda` 環境自學建議、官方入門資源與單位／公式速查表。
- `01_paper_reading`：三份必讀文獻、建議閱讀順序與討論筆記模板。
- `02_chip_design`：四份 `Qiskit Metal` 與電磁模擬練習（M1–M4）及 solver 檢查清單。
- `03_numerical_simulation`：四份 `QuTiP` 與 `scqubits` 數值模擬練習（Q1–Q4）。
- `04_qick`：FPGA 量測基礎、官方 QICK demo 與實驗室腳本索引。
- `references`：官方文件總索引。

官方軟體連結最近一次檢查時間為 November 4, 2026；實作時請記錄你實際使用的套件版本。
