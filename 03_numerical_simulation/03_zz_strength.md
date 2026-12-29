# Q3 | Static ZZ Strength（靜態 ZZ 耦合強度）

請先完成 [Q1](01_spectrum.md)，並沿用完全相同的雙 transmon Hamiltonian 與參數（ $f_1 = 5.0\text{ GHz}$ 、 $\alpha_1 = -0.25\text{ GHz}$ 、 $\alpha_2 = -0.28\text{ GHz}$ 、 $g = 0.020\text{ GHz}$ ，掃描 $f_2 \in [4.4, 5.7]\text{ GHz}$ ）。

## 學習資源

- [QuTiP Basic Operations](https://qutip.readthedocs.io/en/stable/guide/guide-basics.html)：eigenstates、overlaps 與 expectation values。
- [QuTiP Tensor Products](https://qutip.readthedocs.io/en/stable/guide/guide-tensor.html)：composite bases 與 operators。
- [QuTiP Master Equation Guide](https://qutip.readthedocs.io/en/stable/guide/dynamics/dynamics-master.html)：供延伸練習（conditional Ramsey）使用。

這些資源教你工具用法，你需要自己組合它們來建構 ZZ 模型並標記正確的 dressed states。

## 什麼是 Static ZZ？

Static ZZ 是指當其中一顆 qubit 從 $|0\rangle$ 切換到 $|1\rangle$ 時，另一顆 qubit transition frequency 的偏移量。例如 qubit 2 在 qubit 1 處於 $|0\rangle$ 時的頻率是 $(E_{01} - E_{00})/h$ ，處於 $|1\rangle$ 時則是 $(E_{11} - E_{10})/h$ ，兩者相減定義為帶正負號的 static ZZ strength：

$$
\zeta = \frac{E_{11} - E_{10} - E_{01} + E_{00}}{h}.
$$

請將 $\zeta$ 以 **`MHz`** 表示。每個 $E_{ij}$ 是對應到 bare state $|ij\rangle$ 的 dressed energy。在有效的對角化雙量子位元 Hamiltonian（寫在 $H/h$ 中）裡，這個互動項是 $(\zeta/4)\,Z \otimes Z$ （慣例 $Z|0\rangle = |0\rangle$ 、 $Z|1\rangle = -|1\rangle$ ）。殘留的 static ZZ 會在 qubit idle 時累積非預期的 conditional phase。

在遠離交叉點的 perturbative（dispersive）區域，對兩顆 weakly anharmonic transmons（定義 $\Delta = f_1 - f_2$ ），二階微擾估算式為：

$$
\zeta \approx \frac{2g^2(\alpha_1 + \alpha_2)}{(\Delta + \alpha_1)(\Delta - \alpha_2)}.
$$

## FTF 文獻對照

Fluxonium–transmon–fluxonium（FTF）架構透過可調頻的 transmon coupler 耦合兩顆 fluxonium。請參閱 `§5.1.2` 與 `Figs. 5-1`、`5-3`，觀察它如何抑制 static ZZ，以及實測與模擬 $\zeta$ 隨 coupler flux 的變化。[Leon Ding 的論文 Chapter 5](<../01_paper_reading/ding-leonding-phd-physics-2023-thesis (1).pdf>)

## 練習內容

1. 定義一套一致的四態標籤指派規則（例如基於最大 overlap 的一對一指派），避免把同一個 eigenstate 同時貼上兩個標籤。
2. 掃描 $f_2$ ，並將 $\zeta$ （`MHz`）與四個 dressed states 的最大 bare-state overlaps 並列畫圖。
3. 辨識強烈的 $|11\rangle\text{–}|20\rangle$ 或 $|11\rangle\text{–}|02\rangle$ mixing 區域，說明在哪裡「computational-state ZZ」的詮釋不再可靠。
4. 比較 $g = 0,\ 10,\ 20\text{ MHz}$ ，並討論在 dispersive 操作點的變化趨勢（可順便疊上二階微擾公式做比較！）。
5. 比較 $N = 2,\ 3,\ 4,\ 5$ ，解釋高能階（尤其 $|20\rangle$ 與 $|02\rangle$ ）在 static ZZ 中扮演的角色。
6. 在弱混合的操作點，推導並說明 $\zeta$ 與有效 $Z \otimes Z$ 係數、conditional frequency shift 以及 $2\pi$ 慣例的關係。

## 自檢基準（Sanity Check）

- $g = 0$ 時， $\zeta$ 必須在整個掃描範圍內為 $0\text{ MHz}$ 。
- **$N = 2$ 時 $\zeta$ 應該幾乎是 $0$ ！**（因為少了 $|20\rangle$ 與 $|02\rangle$ 的推擠，這是理解「為什麼高能階造成 ZZ」最棒的測試。）
- $g = 20\text{ MHz}$ 時，由二階微擾公式粗估：
  - $f_2 = 4.5\text{ GHz}$ （ $\Delta = +0.5\text{ GHz}$ ）： $\zeta \approx -2.17\text{ MHz}$
  - $f_2 = 5.5\text{ GHz}$ （ $\Delta = -0.5\text{ GHz}$ ）： $\zeta \approx -2.57\text{ MHz}$
  - 在 $f_2 \approx 4.75\text{ GHz}$ 與 $5.28\text{ GHz}$ 附近（straddling regime 邊界） $\zeta$ 會發散並變號。

## 延伸練習

對控制量子位元的兩個初態（ $|0\rangle$ 與 $|1\rangle$ ）分別做 conditional Ramsey 演化，從相位累積速率反推 $\zeta$ ，並與能階差法比較；如果 exchange dynamics 仍明顯，說明它如何影響詮釋。

## 交付與自檢清單（Deliverables）

- $\zeta$ （`MHz`）vs. $f_2$ 圖（比較 $g = 0,\ 10,\ 20\text{ MHz}$ 與二階微擾曲線），並附上對應的 four-state overlaps 圖。
- $N = 2,\ 3,\ 4,\ 5$ 的比較圖與物理說明。
- 清楚寫出你使用的 state-assignment 演算法。

## 常見踩坑

- **只用能量排序找 $E_{11}$**：一旦穿過 $|11\rangle\text{–}|20\rangle$ 或 $|11\rangle\text{–}|02\rangle$ 交叉點，排序結果會錯把 $|20\rangle$ 當 $|11\rangle$ ，導致 $\zeta$ 瞬間亂跳。

**討論題**：當 $\zeta$ 曲線突然跳變時，你怎麼區分它是「真正的物理效應」、「label switching」，還是「數值問題」？
