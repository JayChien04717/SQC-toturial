# 03 | Numerical Simulation（數值模擬）

請先由官方文件學習 `QuTiP` 與 `scqubits` 的操作方式，再依照下列題目、Hamiltonian 慣例與參數自己建立模擬模型。

## 模擬工具

- **`QuTiP`**：通用的開放量子系統模擬工具，適合自建 Hamiltonian、time-dependent drive 與 dissipation。[QuTiP documentation](https://qutip.readthedocs.io/en/stable/)
- **`scqubits`**：專為 superconducting circuits 設計的套件，方便計算 transmon / fluxonium spectrum、parameter sweeps 與 matrix elements。在 **Q2** 中建議用來交叉驗證你用 `QuTiP` 算出的 fluxonium 結果。[scqubits documentation](https://scqubits.readthedocs.io/en/latest/)

## `QuTiP` 必讀文件

1. [Basic Operations on Quantum Objects](https://qutip.readthedocs.io/en/stable/guide/guide-basics.html)：`Qobj`、states、operators、eigenstates 與 expectation values。
2. [Tensor Products and Partial Traces](https://qutip.readthedocs.io/en/stable/guide/guide-tensor.html)：composite Hilbert spaces 與 subsystem ordering。
3. [Lindblad Master Equation Solver](https://qutip.readthedocs.io/en/stable/guide/dynamics/dynamics-master.html)：closed / open system dynamics。
4. [Time-dependent Hamiltonians](https://qutip.readthedocs.io/en/stable/guide/dynamics/dynamics-time.html)：pulses 與時間相依係數。

## 練習清單

| 練習 | 目標 |
|---|---|
| [Q1: Spectrum](01_spectrum.md) | 建構雙 transmon Hamiltonian、辨識能階與 avoided crossings |
| [Q2: Fluxonium spectrum vs. flux](02_fluxonium_spectrum.md) | 掃描 external flux，畫出 fluxonium spectrum 與 charge / phase matrix elements |
| [Q3: ZZ strength](03_zz_strength.md) | 計算 static ZZ strength，並連結到 FTF 架構 |
| [Q4: Time-domain pulses](04_time_domain_pulse.md) | 觀察 Rabi oscillations、校正 pulse，並研究 leakage 與 dissipation |

- `Q1`、`Q3`、`Q4` 使用 weakly anharmonic Duffing transmon 模型；`Q2` 則引入 fluxonium Hamiltonian 與 LC oscillator basis。
- 每次計算前請先確認：equations、parameters、units（`H/h` vs. `H/ℏ`）、initial state、basis、truncation 與 numerical settings。
- 練習中的數值是教學假設參數；若之後要用來模擬你在 `M1–M4` 設計的元件，請一致地替換成自己萃取出的參數。
