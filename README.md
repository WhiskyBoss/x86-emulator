# x86 子集模擬器 x86 Subset Emulator

單一檔案網站（`index.html`，無外部相依）：x86 組合語言教學子集的組譯器 + 模擬器，繁體中文介面。

## 支援子集（頁面有誠實標示：不是完整 x86）

- 指令：`mov add sub cmp jmp je jne jl jge jg jle call ret push pop inc dec xor and or shl shr lea nop hlt`
- 暫存器：`eax ebx ecx edx esi edi esp ebp eip`，外加低位元組 `al bl cl dl`；旗標 `ZF SF CF OF`（含 inc/dec 不改 CF、邏輯運算清 CF/OF 等 x86 慣例）。
- 定址：`[reg]`、`[reg±位移]`、`[標籤]`、`[位址]`（無 SIB 縮放索引）；dword 與 byte 存取（無 word）；`db`/`dd` 資料指令；標籤、註解、十進位/`0x`/`0b`/負數/字元立即值、`_start` 入口。
- 記憶體 64 KiB，資料區自 `0x1000`，堆疊自 `0x10000` 向下，little-endian。指令未真正編碼成機器碼，eip 為教學位址（頁面有標示）。

## 功能

組譯錯誤逐行回報、指令清單（目前 eip 高亮、點圓點設中斷點）、單步／執行（可調速、500k 步保護）／重置、暫存器（十六進位/無號/有號）、旗標與白話解釋、記憶體 hex dump、堆疊內容。預設程式：迴圈加總 1..10（eax=55）、fib(10)（eax=55）、strlen（ecx=10）、遞迴階乘 fact(5)（eax=120，無乘法指令故用重複加法）。

## 測試

`window.__app` 暴露 `assemble / createMachine / step / getState / PRESETS`。jsdom 測試見 `~/workspace/tests-tmp/test-x86-emulator.js`（72 項全過）。

教育用途；所有計算在本機瀏覽器執行。
