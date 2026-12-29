# 00 | Preparation（前置準備）

## 先備知識

開始前建議具備基本的 linear algebra、LC circuit、quantum states 與 operators、complex data（複數資料處理與擬合）以及基礎 Python 能力。遇到安裝或 API 問題時，請優先查閱官方文件，並養成記錄套件版本與完整錯誤訊息的習慣。

## 環境設定（建議使用 `conda` 自行建立）

本教材**不提供寫死的環境檔**，希望各位藉由自己建立與管理虛擬環境，熟悉科研常用的工具鏈。建議使用 **conda**（`Miniforge` / `Miniconda`）：

1. **分開管理不同用途的環境**，避免套件版本互相打架：
   - 例如一個給 `Qiskit Metal`（它對 Python 與相依套件版本通常比較嚴格）。
   - 另一個給數值模擬（`QuTiP`、`scqubits`、`numpy`、`scipy`、`matplotlib`）。
2. **常用 `conda` 操作流程**（請自行查閱官方文件確認指令細節與相容版本）：
   - 建立環境：`conda create -n <env_name> python=<version>`
   - 啟動環境：`conda activate <env_name>`
   - 安裝套件：優先依各套件官方文件選擇 `conda install` 或在環境內用 `pip install`
   - 確認目前版本：`python -c "import qutip, scqubits; print(qutip.__version__, scqubits.__version__)"`（或 `conda list`）
   - 備份與重現：`conda env export --from-history > environment.yml`
3. **版本注意事項**：
   - `QuTiP 4` 與 `QuTiP 5` 的部分 API（例如 solver 回傳格式、options、tensor 行為）有差異；閱讀範例程式碼時請先對照你安裝的實際版本。
   - 若之後需要跟同學或學長重現模擬，請附上你的 OS、Python 版本、各套件版本與使用的 solver。
4. **下載 repo 時記得拉取 `Git LFS` 檔案**：
   - [LongNguyen_thesis_final.pdf](../01_paper_reading/LongNguyen_thesis_final.pdf) 是以 `Git LFS` 追蹤的 PDF。如果你只跑 `git clone` 卻打不開該檔案（檔案只有一百多 bytes），請先安裝 `git-lfs`，再於 repo 根目錄執行：
     ```bash
     git lfs install
     git lfs pull
     ```

## 官方入門起點

- [Qiskit Metal / Quantum Metal](https://qiskit-community.github.io/qiskit-metal/)：從 `Get Started → Installing` 與 `Choose Your Path` 開始。
- [Metal tutorials](https://qiskit-community.github.io/qiskit-metal/tut/)：先完成 Part 1，再看 Part 2 的 components、pins 與 routing。
- [QuTiP documentation](https://qutip.readthedocs.io/en/stable/)：從 Installation 與 Users Guide 開始。
- [scqubits documentation](https://scqubits.readthedocs.io/en/latest/)：從 Install、Basics 與 Single-Qubit Parameter Sweep 開始，適合做 superconducting circuit models 與 flux sweeps。
- [QuTiP Basic Operations](https://qutip.readthedocs.io/en/stable/guide/guide-basics.html)：學習 `Qobj`、states、operators、expectation values 與 eigenstates。
- [QuTiP Tensor Products](https://qutip.readthedocs.io/en/stable/guide/guide-tensor.html)：學習 composite operators 與 subsystem ordering。
- [Conda documentation](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html)：若不熟虛擬環境管理，可先看 Getting Started。

## 準備練習 P0

1. 自行用 `conda` 建立所需環境，記錄你的 OS、Python、套件版本與可用的 EM solver。
2. 完成一個 `Qiskit Metal` 官方入門範例，指出其中一個 component、一個 pin 與一個幾何參數。
3. 完成一個 `QuTiP` 官方基礎範例，說明 state、operator 與 expectation value 的差別。
4. 確認實驗室是否有 `Q3D` / `HFSS` license；若沒有，詢問指導者要改用哪套 solver，或先從數值模擬（`03_numerical_simulation`）開始。
5. 讀完 [Units, Notation, and Formulas](units.md)，找出兩個最容易出錯的單位轉換（例如 $H/h$ vs. $H/\hbar$ 、 $\Delta f$ vs. $\kappa$ ）。
6. 確認 [01_paper_reading](../01_paper_reading/README.md) 中的三份 PDF 都能正常開啟。

**交付與討論重點**：用自己的話說明每個入門範例在做什麼，以及你是怎麼確認環境與計算結果有正確跑起來的。

## 各工具的角色分工

- `Qiskit Metal`：負責幾何 layout 與連接分析工具；靜電（electrostatic）與全波（full-wave）計算需透過對應的 EM solver（如 `Q3D` / `HFSS`）。
- `QuTiP`：負責建構 Hamiltonian、求解本徵系統與模擬 time-dependent dynamics / dissipation。
- `scqubits`：提供現成的 superconducting circuit models，方便計算 spectrum、parameter sweeps 與 matrix elements。

沒有電磁模擬軟體授權時，可以直接先做 `03_numerical_simulation`。
