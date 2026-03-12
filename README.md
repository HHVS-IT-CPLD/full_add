# 全加器 (Full Adder) - Verilog 實現

## 📋 專案說明

這是一個用 **Verilog HDL** 語言設計的**一位數全加法器** (1-bit Full Adder)。全加器是數位邏輯電路中的基本組件，可用於實現多位數加法運算、運算單元等應用。

---

## 🎯 功能簡介

### 模組名稱
```
full_adder
```

### 輸入埠
| 埠名 | 寬度 | 說明 |
|------|------|------|
| `A` | 1-bit | 第一個操作數 |
| `B` | 1-bit | 第二個操作數 |
| `Cin` | 1-bit | 進位輸入（來自低位的進位） |

### 輸出埠
| 埠名 | 寬度 | 說明 |
|------|------|------|
| `Sum` | 1-bit | 這一位的和 |
| `Cout` | 1-bit | 向高位的進位輸出 |

---

## 📊 邏輯方程式

### Sum（和）
```
Sum = A ⊕ B ⊕ Cin
```
使用三輸入 XOR 門，計算三個輸入的異或。

### Cout（進位輸出）
```
Cout = (A · B) + (B · Cin) + (A · Cin)
```
當至少有兩個輸入為 1 時，產生進位。

---

## 📑 真值表

| A | B | Cin | Sum | Cout | 說明 |
|---|---|-----|-----|------|------|
| 0 | 0 | 0 | 0 | 0 | 0 + 0 + 0 = 0，無進位 |
| 0 | 0 | 1 | 1 | 0 | 0 + 0 + 1 = 1，無進位 |
| 0 | 1 | 0 | 1 | 0 | 0 + 1 + 0 = 1，無進位 |
| 0 | 1 | 1 | 0 | 1 | 0 + 1 + 1 = 2，有進位 |
| 1 | 0 | 0 | 1 | 0 | 1 + 0 + 0 = 1，無進位 |
| 1 | 0 | 1 | 0 | 1 | 1 + 0 + 1 = 2，有進位 |
| 1 | 1 | 0 | 0 | 1 | 1 + 1 + 0 = 2，有進位 |
| 1 | 1 | 1 | 1 | 1 | 1 + 1 + 1 = 3，有進位 |

---

## 🏗️ 電路實現原理

### 組合邏輯設計
全加器採用**組合邏輯** (Combinational Logic) 設計，沒有時序元件（暫存器或記憶體）：

```
    A ─────┐
           ├──> XOR ─┐
    B ─────┘         ├──> XOR ──> [Sum]
                     │
    Cin ────────────┘

    A ─────┐
           ├──> AND ─┐
    B ─────┘         │
                     ├──> OR ──> [Cout]
    B ─────┐         │
           ├──> AND ─┤
    Cin ───┘         │
                     │
    A ─────┐         │
           ├──> AND ─┘
    Cin ───┘
```

### Verilog 實現方式
使用 `assign` 連續指派語句實現組合邏輯。這種方式簡潔高效，設計時序短，適合於高速電路。

---

## 💥 應用場景

### 1. **多位數加法器**
串聯多個全加器可實現 N 位數加法器：

```
    A[0] ──┐
    B[0] ──┼──> Full_Adder ──> Sum[0]
    0 ─────┘         │
                     └──> Cout ──┐
                                 │
    A[1] ──┐                      │
    B[1] ──┼──> Full_Adder ──> Sum[1]
    Cout ──┘  (來自 bit 0)
                     │
                     └──> Cout ──> ...
```

### 2. **CPU 算術邏輯單元 (ALU)**
作為 CPU 中執行加減法運算的核心組件。

### 3. **數位濾波器**
在數位訊號處理中用於快速累加運算。

### 4. **計數器**
用於二進制計數器的遞增邏輯。

---

## 🔧 使用方法

### 例化全加器
```verilog
// 外部模組例化
full_adder my_full_adder (
    .A(input_a),
    .B(input_b),
    .Cin(carry_in),
    .Sum(output_sum),
    .Cout(carry_out)
);
```

### 在 Quartus Prime 中使用

1. **新增檔案**
   - 將 `full_add.v` 複製到專案目錄

2. **設定頂層模組**
   - 在 Quartus 中將 `full_adder` 設為頂層模組

3. **編譯設計**
   - 執行 Quartus 的「Analysis & Synthesis」（分析與合成）

4. **位置與配置**
   - 進行「Place & Route」以配置到具體硬體（如 Altera FPGA）

5. **程式燒錄**
   - 生成 `.sof` 或 `.pof` 檔案並下載到 FPGA

---

## 📈 性能指標

### 硬體資源使用
- **邏輯門數**：約 9 個基本門（3 個 XOR + 3 個 AND + 1 個 OR）
- **延遲時間**：典型值 ~8-10ns（取決於製程技術）
- **功耗**：極低（僅在有轉換時消耗功率）

### 時序特性
| 項目 | 典型值 |
|------|--------|
| 傳播延遲 (Sum) | ~8ns |
| 傳播延遲 (Cout) | ~6ns |
| 最大時鐘頻率 | >100MHz |

---

## 🔍 設計變體

### 變體 1: 使用行為描述
```verilog
always @(*) begin
    {Cout, Sum} = A + B + Cin;
end
```

### 變體 2: 基於多工器的實現
```verilog
assign {Cout, Sum} = A + B + Cin;
```

### 變體 3: 結構化設計（半加器 + XOR）
```verilog
wire p, g;
assign p = A ^ B;           // 部分進位（Propagate）
assign g = A & B;           // 生成進位（Generate）
assign Sum = p ^ Cin;
assign Cout = g | (p & Cin);
```

---

## 📚 相關概念

### 進位傳播延遲 (Carry Propagation Delay)
多位加法器的速度受限於進位信號從最低位傳播到最高位的時間。這被稱為「進位漣漪」(Carry Ripple)。

### 改進方案
- **超前進位加法器** (Carry Lookahead Adder, CLA)
- **條件和加法器** (Conditional Sum Adder)
- **前綴加法器** (Prefix Adder)

這些方案可有效降低進位延遲，提升加法速度。

---

## 🧪 測試建議

### 功能驗證
1. 使用模擬工具（如 ModelSim、Vivado 等）對所有 8 種輸入組合進行模擬
2. 確認輸出 Sum 和 Cout 與真值表相符
3. 檢查時序路徑是否滿足設計要求

### 編譯驗證
1. 在 Quartus Prime 中執行綜合，確保無語法錯誤
2. 檢查邏輯合成報告，驗證使用的資源與預期相符

---

## 📝 檔案清單

```
full_add/
├── full_add.qpf          # Quartus 專案檔案
├── full_add.qsf          # Quartus 設定檔案
├── full_add.v            # Verilog 設計檔案（本模組）
├── README.md             # 本說明文件
└── db/                   # Quartus 資料庫目錄
```

---

## 📞 補充說明

### 在 80 位數加法器中的應用
```verilog
module adder_8bit(
    input [7:0] A, B,
    input Cin,
    output [7:0] Sum,
    output Cout
);

wire [7:0] c;  // 進位鏈

assign c[0] = Cin;

// 級聯 8 個全加器
genvar i;
generate
    for(i = 0; i < 8; i = i + 1) begin : FA
        full_adder fa_inst(
            .A(A[i]),
            .B(B[i]),
            .Cin(c[i]),
            .Sum(Sum[i]),
            .Cout(c[i+1])
        );
    end
endgenerate

assign Cout = c[8];

endmodule
```

---

**版本**：1.0  
**設計日期**：2026年3月12日  
**語言**：Verilog HDL  
**相容性**：Quartus Prime、Vivado、ModelSim 等標準工具
