# Q1 | Spectrum and Avoided Crossings（能譜與反交叉）

## 學習資源

- [QuTiP Basic Operations](https://qutip.readthedocs.io/en/stable/guide/guide-basics.html)：eigenenergies、eigenstates 與 state projections。
- [QuTiP Tensor Products](https://qutip.readthedocs.io/en/stable/guide/guide-tensor.html)：composite systems。
- 延伸連結：[Metal Transmon Analytics](https://qiskit-community.github.io/qiskit-metal/tut/4-Analysis/4.32-Transmon-analytics-HCPB.html)，串聯電路模型與能階。

## 教學模型與參數

使用兩個 weakly anharmonic Duffing transmons，並在 rotating-wave approximation（RWA）下加入 exchange coupling。寫在 $H/h$ （單位：`GHz`）慣例下：

$$
\frac{H}{h} = \sum_{j=1}^{2}\left( f_j \hat{a}_j^\dagger \hat{a}_j + \frac{\alpha_j}{2}\hat{a}_j^\dagger \hat{a}_j^\dagger \hat{a}_j \hat{a}_j \right) + g\left(\hat{a}_1^\dagger \hat{a}_2 + \hat{a}_1 \hat{a}_2^\dagger\right).
$$

其中 $\hat{a}_1 = \hat{a} \otimes I$ 、 $\hat{a}_2 = I \otimes \hat{a}$ （請自行確認你慣用的 tensor ordering）。

- $f_1 = 5.0\text{ GHz}$ ；將 $f_2$ 由 $4.4$ 掃描到 $5.7\text{ GHz}$ （至少 `201` 個點）。
- $\alpha_1 = -0.25\text{ GHz}$ ， $\alpha_2 = -0.28\text{ GHz}$ 。
- $g = 0.020\text{ GHz}$ （ $= 20\text{ MHz}$ ）。
- 先從每個 transmon $N = 4$ 個 levels 開始，並比較不同 truncation。

## 練習內容

1. 先算單一 transmon 的低能階與 transition frequencies，確認 $E_1 - E_0 = f_j h$ 、 $E_2 - E_1 = (f_j + \alpha_j) h$ （驗證參數定義無誤）。
2. 建構雙 transmon Hilbert space，掃描 $f_2$ 並畫出相對於 ground state $E_0$ 的低能階能譜 $(E_k - E_0)/h$ 。
3. 辨識單激發（single-excitation）avoided crossing，並比較 $g = 0,\ 10,\ 20\text{ MHz}$ 。
4. 計算 dressed states 與 bare states $|n_1 n_2\rangle$ 的 overlaps $|\langle n_1 n_2 | \psi_k \rangle|^2$ 來解釋 mode mixing；**區分「依能量排序的標籤」與「依態特性（state character）定義的標籤」**。
5. 比較 $N = 3,\ 4,\ 5$ 時你關注的能階差異，說明 truncation 收斂的適用範圍。
6. 自選一個 drive operator（例如 $\hat{a}_1 + \hat{a}_1^\dagger$ ），討論什麼是 bright 與 dark transitions（可選做：畫出對應的 transition matrix elements）。

## 自檢基準（Sanity Check）

- $g = 0$ 時，能譜必須完全退回兩個獨立 transmon 的能量疊加（無 avoided crossing）。
- $f_2 = f_1 = 5.0\text{ GHz}$ 且 $g = 20\text{ MHz}$ 時，單激發態 $|10\rangle$ 與 $|01\rangle$ 的 avoided crossing 最小能隙應為 **$2g = 40\text{ MHz}$**。
- 在 $f_2 = 4.75\text{ GHz}$ 與 $5.28\text{ GHz}$ 附近，會分別看到 $|11\rangle$ 與 $|20\rangle$ 、 $|02\rangle$ 的交叉／反交叉（先用 $g = 0$ 核對交叉點位置！）。

## 交付與自檢清單（Deliverables）

- $(E_k - E_0)/h$ vs. $f_2$ 能譜圖（比較 $g = 0,\ 10,\ 20\text{ MHz}$ ，並標出 $|10\rangle\text{–}|01\rangle$ 與 $|11\rangle\text{–}|20\rangle / |02\rangle$ 區域）。
- 在 avoided crossing 附近的 bare-state overlap 圖，說明態混合與標籤交換。
- $N = 3,\ 4,\ 5$ 的最大能階誤差比較表。

## 常見踩坑

- **忘記 `a† a† a a` 和 `(a† a)^2` 的差別**：Duffing 項是 $\frac{\alpha}{2}\hat{a}^\dagger \hat{a}^\dagger \hat{a} \hat{a} = \frac{\alpha}{2}\hat{n}(\hat{n} - 1)$ ，不是 $\frac{\alpha}{2}\hat{n}^2$ （後者會把 $f_{01}$ 也偏移 $\alpha/2$ ！）。
- **只看 `eigenenergies()` 排序**：穿過 avoided crossing 時能量順序會互換，若沒搭配 overlap 就容易誤判能階身份。

**討論題**：eigenenergy diagram 和實驗量到的 absorption spectrum 有什麼不同？是不是每個能量差 $\Delta E$ 都代表會量到一條吸收峰？
