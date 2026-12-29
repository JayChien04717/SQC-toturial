# Solver Preparation and Checks（EM Solver 檢查清單）

請先從官方 [Render to Ansys tutorial](https://qiskit-community.github.io/qiskit-metal/tut/3-Renderers/3.3-Render-your-design-to-Ansys.html) 入門，再依 [M2](02_capacitance_ec.md)–[M4](04_linewidth.md) 連結的教學學習實作細節。

## 求解前檢查

- 說明為什麼這個問題適合用 `Q3D`、`HFSS` 或其他 solver，以及它能／不能決定哪些物理量。
- 記錄 `Qiskit Metal`、renderer、solver 與 OS 的版本，並確認 license 可用。
- 檢查幾何單位、substrate 材料與介電常數（ $\varepsilon_r$ ）、金屬厚度設定、ground connectivity、signal nets 與 coupling gaps。
- 說明 **Josephson junction** 在 electrostatic（`Q3D`）與 eigenmode（`HFSS`）兩種計算中的處理差異（open vs. lumped inductance / sheet）。
- 確認 ports、open / short / 50 Ω terminations、boundary conditions 與 airbox 尺寸。

## 求解後檢查

- 保留一份可重現的專案檔，並記錄你修改過的所有非預設設定（non-default settings）。
- **Capacitance（M2）**：標明 node ordering、matrix convention（Maxwell / SPICE）、reference ground 與單位。
- **Eigenmodes（M3）**：檢查頻率、field patterns、mode labels 與 mesh dependence。
- **$S_{21}$ （M4）**：檢查複數資料、sweep 設定、calibration 與 fitting residuals。
- 若收斂檢查未通過，先診斷可能原因（mesh seeding、airbox、port 定義、sweep step），再決定下一步修改什麼。

**討論題**：如果把你的設定交給另一位同學，他能不能重建出完全相同的物理問題？還有哪些資訊可能漏寫了？
