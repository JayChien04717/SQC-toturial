# Q2 | Fluxonium Spectrum and Matrix Elements vs. Flux（Fluxonium 能譜與躍遷矩陣元）

## 學習資源

1. 複習 operator 建構、對角化與 matrix elements。[QuTiP quantum object documentation](https://qutip.readthedocs.io/en/stable/apidoc/quantumobject.html)
2. 了解 fluxonium Hamiltonian 以及 charge / phase 在 LC oscillator basis 中的矩陣表示；比較結果時請核對下方 Hamiltonian 慣例。[scqubits fluxonium reference](https://scqubits.readthedocs.io/en/latest/api-doc/_autosummary/scqubits.core.fluxonium.Fluxonium.html)
3. 參考 `Fig. 6.25` 的實測 two-tone fluxonium spectrum 與 `§6.2` 的 selection rules 討論。[Long Nguyen 的論文](../01_paper_reading/LongNguyen_thesis_final.pdf)

## 教學模型與參數

考慮單一 fluxonium，教學參數為 $E_J/h = 4.0\text{ GHz}$ 、 $E_C/h = 1.0\text{ GHz}$ 、 $E_L/h = 0.5\text{ GHz}$ 。將 reduced external flux $f = \Phi_{\mathrm{ext}}/\Phi_0$ 由 $0$ 掃描至 $1$ （務必包含 $f = 0.5$ ）。採用以下 Hamiltonian 慣例：

$$
H = 4E_C\hat{n}^2 + \frac{E_L}{2}(\hat{\varphi} - 2\pi f)^2 - E_J\cos\hat{\varphi}.
$$

其中 $\hat{n}$ 為 dimensionless Cooper-pair number operator， $\hat{\varphi}$ 為 dimensionless junction phase operator；在未截斷的 Hilbert space 中兩者共軛，滿足 $[\hat{\varphi}, \hat{n}] = i$ 。

> 提示：在對應 $4E_C\hat{n}^2 + \frac{E_L}{2}\hat{\varphi}^2$ 的 LC harmonic oscillator basis 中，先確認你的 $\hat{\varphi} = \varphi_{\mathrm{zpf}}(\hat{a} + \hat{a}^\dagger)$ 與 $\hat{n} = i n_{\mathrm{zpf}}(\hat{a}^\dagger - \hat{a})$ 符號與係數，使 $\varphi_{\mathrm{zpf}} = (2E_C/E_L)^{1/4}$ 、 $n_{\mathrm{zpf}} = (E_L / (32E_C))^{1/4}$ 且 $[\hat{\varphi}, \hat{n}] = i$ （若對照 `scqubits` 的 $\phi_{\mathrm{osc}} = (8E_C/E_L)^{1/4}$ 慣例，注意兩者差了 $\sqrt{2}$ ： $\varphi_{\mathrm{zpf}} = \phi_{\mathrm{osc}}/\sqrt{2}$ ）。

## 練習內容

1. 用 `QuTiP` 在截斷的 LC oscillator basis 中建構 $\hat{n}$ 、 $\hat{\varphi}$ 與 $H$ ；在每個 flux bias 點對角化 $H$ 並保留最低五個 eigenstates（ $|0\rangle$ – $|4\rangle$ ）。（可用 `scqubits` 交叉驗證結果。）
2. **Spectrum plot**：畫出 $(E_j - E_0)/h$ （ $j = 1,\ldots,4$ ，單位 `GHz`）對 $\Phi_{\mathrm{ext}}/\Phi_0$ 的圖。比較 $f = 0$ 與 $f = 0.5$ （sweet spot）的能譜差異，並與 `Fig. 6.25` 實測能譜做定性對照。
3. **Charge matrix elements**：畫出 $|\langle i|\hat{n}|j\rangle|$ 對 $\Phi_{\mathrm{ext}}/\Phi_0$ 的圖，包含 $0\to 1$ 、 $0\to 2$ 、 $0\to 3$ 、 $1\to 2$ 四個 transitions。
4. **Phase matrix elements**：畫出同一組 transitions 的 $|\langle i|\hat{\varphi}|j\rangle|$ 。兩個 operator 都必須轉換到每個 bias 點對應的 energy eigenbasis 中評估。
5. 在 $f = 0$ 與 $f = 0.5$ ，利用位能的對稱性與 eigenstates 的 parity 解釋哪些 matrix elements 必須為零；比較遠離 sweet spot 時 charge 與 phase 兩張圖的差異。作為一致性驗證，請由 $[H, \hat{\varphi}]$ 推導出兩個非對角矩陣元之間的關係式並用數值檢查。
6. 提高 LC oscillator basis cutoff $N_{\mathrm{cut}}$ ，檢查能譜與 matrix elements 的收斂性；確認端點 $f = 0$ 與 $f = 1$ 的 transition frequencies 一致（週期為一個 $\Phi_0$ ），並區分微小的數值殘留（numerical residue）與物理上允許的 transition。

## 交付與自檢清單（Deliverables）

- 三張圖：spectrum vs. flux、 $|\langle i|\hat{n}|j\rangle|$ vs. flux、 $|\langle i|\hat{\varphi}|j\rangle|$ vs. flux。
- 由 $[H, \hat{\varphi}]$ 推導出的 $\langle i|\hat{n}|j\rangle$ 與 $\langle i|\hat{\varphi}|j\rangle$ 關係式，以及數值驗證誤差。
- Basis cutoff 收斂測試（例如 $N_{\mathrm{cut}}$ 增加前後的頻率與 matrix element 變化），以及與 `scqubits` 的比對結果。

## 常見踩坑

- **把 $\cos\hat{\varphi}$ 誤當逐元素取 `cos`**：必須用矩陣函數（`Qobj.cosm()` 或 `scipy.linalg.cosm`），不是對矩陣元件做 `np.cos(phi)`！
- **忘記 `φ` 偏移的等價性／截斷影響**： $f = 0$ 與 $f = 1$ 在理論上等價，但若 `N_cut` 太小，位能最低點偏離原點時 $f = 1$ 會比 $f = 0$ 更容易不收斂（可試試將 `φ_ext` 放進 cosine 項 $-E_J\cos(\hat{\varphi} + 2\pi f)$ vs. 二次項比較收斂速度）。
