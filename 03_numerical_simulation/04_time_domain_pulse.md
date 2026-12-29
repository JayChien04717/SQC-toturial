# Q4 | Time-Domain Pulses, Leakage, and Dissipation（時域脈衝、洩漏與耗散）

## 學習資源

- [Lindblad Master Equation Solver](https://qutip.readthedocs.io/en/stable/guide/dynamics/dynamics-master.html)：initial states、dynamics 與 expectation values。
- [Time-dependent Hamiltonians](https://qutip.readthedocs.io/en/stable/guide/dynamics/dynamics-time.html)：time-dependent drives。
- [Solver API](https://qutip.readthedocs.io/en/stable/apidoc/solver.html)：tolerances、internal step sizes 與 result storage。

## 教學模型與參數

考慮單一 transmon： $f_{01} = 5.0\text{ GHz}$ 、 $\alpha = -0.25\text{ GHz}$ 。先從 $N = 3$ levels 與初態 $|0\rangle$ 開始。

在以驅動頻率 $f_d$ 旋轉的 rotating frame 與 RWA 下，一個共振（ $\delta = f_{01} - f_d = 0$ ）且相位固定的微波脈衝可寫作（ $H_{\mathrm{rot}}/\hbar$ 單位：`rad/ns`）：

```math
\frac{H_{\mathrm{rot}}(t)}{\hbar} = 2\pi\left[\delta\,\hat{a}^\dagger \hat{a} + \frac{\alpha}{2}\hat{a}^\dagger \hat{a}^\dagger \hat{a}\hat{a}\right] + \frac{\Omega(t)}{2}\left(\hat{a} + \hat{a}^\dagger\right),
```

其中 $\Omega(t)$ 為 pulse envelope（單位：`rad/ns`；若改寫在 $H_{\mathrm{rot}}/h$ 裡，記得確認 $2\pi$ 因子）。

對於包含耗散（dissipation）的比較，使用 **$T_1 = 30\ \mu\text{s} = 30000\text{ ns}$** 與 **$T_\phi = 50\ \mu\text{s} = 50000\text{ ns}$**（所有時間統一用 **`ns`**）：

- Relaxation Rate： $\gamma_1 = 1/T_1 \approx 3.33 \times 10^{-5}\text{ ns}^{-1}$
- Pure Dephasing Rate： $\gamma_\phi = 1/T_\phi = 2.00 \times 10^{-5}\text{ ns}^{-1}$
- Total $|0\rangle\text{–}|1\rangle$ coherence time： $1/T_2 = 1/(2T_1) + 1/T_\phi \Rightarrow T_2 \approx 27.27\ \mu\text{s}$

> **Collapse operator 檢查**：請自行推導並確認無驅動時 off-diagonal element $\rho_{01}$ 確實以 $e^{-t/T_2}$ 衰減。
> 特別注意 `factor of 2` ：number operator 本徵值差是 $1$ ， $\hat{\sigma}_z$ 則是 $2$ ；請用自由演化數值驗證衰減常數確實等於 $T_2$ 。

```math
L_\phi = \begin{cases}
\sqrt{\gamma_\phi / 2}\,\hat{\sigma}_z, & \hat{\sigma}_z = |0\rangle\langle 0| - |1\rangle\langle 1| \\[6pt]
\sqrt{2\gamma_\phi}\,\hat{a}^\dagger\hat{a}, & \text{multi-level number operator}
\end{cases}
```

## 練習內容

1. 施加一個共振的 square pulse，掃描 pulse duration 或 amplitude 觀察 Rabi oscillations。
2. 改用 Gaussian pulse： $\sigma = 10\text{ ns}$ 、center $t_0 = 40\text{ ns}$ 、模擬區間 $0\text{–}80\text{ ns}$ 。先用二能階面積公式估算初始振幅，再用 amplitude sweep 校正出最佳 $\pi$-pulse。
3. 畫出 pulse envelope 與 $P_0(t)$ 、 $P_1(t)$ 、 $P_2(t)$ ；比較脈衝過程中的**最大瞬態 $P_2$ （transient leakage）**與脈衝結束後的**殘留 $P_2$ （residual leakage）**。
4. 比較 $\sigma = 5,\ 10,\ 20\text{ ns}$ ：隨 $\sigma$ 等比例調整模擬時間窗以完整涵蓋脈衝，並分別重新校正振幅。
5. 比較理想演化（ideal）與加入 $T_1$ 、 $T_\phi$ 後的演化；請分別說明 relaxation 與 pure dephasing 對 $P_1$ 與 $\rho_{01}$ 的影響。
6. 比較 $N = 3,\ 4,\ 5$ ，再收緊 ODE solver tolerances（`atol` / `rtol`）與最大步長（`max_step`）。請記得：**只增加輸出取樣點數（`tlist`）並不是數值積分收斂測試**。
7. 思考：只看到最高的最終 $P_1$ ，能不能證明這是一個高保真度的 single-qubit gate（gate fidelity）？還需要哪些測試？

## 自檢基準（Sanity Check）

- 在 ideal 二能階近似下，Gaussian $\pi$-pulse 面積滿足 $\int_{-\infty}^{\infty} \Omega_0 e^{-(t-t_0)^2/(2\sigma^2)}\,dt = \Omega_0\sqrt{2\pi}\sigma = \pi$ ，因此初始振幅估算值：
  - $\sigma = 5\text{ ns} \Rightarrow \Omega_0 \approx 0.251\text{ rad/ns}$ （ $\Omega_0 / 2\pi \approx 39.9\text{ MHz}$ ）
  - $\sigma = 10\text{ ns} \Rightarrow \Omega_0 \approx 0.125\text{ rad/ns}$ （ $\Omega_0 / 2\pi \approx 20.0\text{ MHz}$ ）
  - $\sigma = 20\text{ ns} \Rightarrow \Omega_0 \approx 0.063\text{ rad/ns}$ （ $\Omega_0 / 2\pi \approx 10.0\text{ MHz}$ ）
- $\sigma$ 越短，頻譜越寬， $|0\rangle\to|1\rangle$ 驅動對 $|1\rangle\to|2\rangle$ 的 off-resonant leakage（ $P_2$ ）就越顯著。

## 交付與自檢清單（Deliverables）

- Square pulse Rabi oscillation 圖，與校正後的 Gaussian pulse envelope + $P_0,\ P_1,\ P_2$ 圖。
- $\sigma = 5,\ 10,\ 20\text{ ns}$ 的最大瞬態 $P_2$ 與最終殘留 $P_2$ 比較表。
- 驗證無驅動自由演化下 $P_1(t) \propto e^{-t/T_1}$ 與 $|\rho_{01}(t)| \propto e^{-t/T_2}$ 的測試圖。
- $N = 3,\ 4,\ 5$ 與 solver tolerance 收斂檢查。

## 常見踩坑

- **Population 總和不為 1 或出現負值**：先檢查 `atol`/`rtol`/`max_step` 是否太鬆，以及 `c_ops` 是否寫錯（例如忘記開根號）。
- **把 $T_\phi$ 與 $T_2$ 搞混，或漏掉 `factor of 2`**：自由演化驗證能立刻抓出這個 bug。
- **時間窗截斷 Gaussian 尾巴**：只跑 $\pm 2\sigma$ 會切掉明顯面積，通常建議至少涵蓋 $\pm 4\sigma$ 。

**延伸練習**：查閱官方文件，試著加上 DRAG pulse、Ramsey / spin echo 序列，或一個 conditional two-qubit pulse，並解釋多出來的物理效應。
