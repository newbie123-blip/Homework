# 41443153

# 作業四：稀疏矩陣的雙環狀鏈結串列實作

## 解題說明

把稀疏矩陣用類似課本上的雙環狀鏈結串列來存非零元素，但沒有用課本上的union把表頭節點、列頭節點、元素節點都塞在一起而是用更直觀的MatrixNode寫法。

## 解題策略

1. 設計MatrixNode存 row、col、value與兩組指標 rowLink、colLink，整張矩陣只共用一個 dummy head，讓同一顆節點同時掛在列與行兩條環狀鏈上。
2. 在insertTerm裡同時維護兩條環狀鏈的排序：rowLink依 (row, col)大小排序、colLink 依 (col, row)大小排序，避免每次運算前還要另外排一次。
3. 把加法與減法收斂進addOrSub(b, sign)，用雙指標合併同座標非零項並捨棄互消為 0 的結果；維度不合時印出錯誤訊息並回傳 Matrix(0, 0)。
4. 實作深拷貝建構子、指派運算子加 if (this == &a) return *this; 防自我賦值並回傳 *this與 clearNodes()，確保記憶體釋放不會重複或懸空。
