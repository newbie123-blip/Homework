# 41443153

# 作業四：稀疏矩陣的雙環狀鏈結串列實作

## 解題說明

把稀疏矩陣用類似課本上的雙環狀鏈結串列來存非零元素，
但沒有用課本上的union把表頭節點、列頭節點、元素節點都塞在一起而是用更直觀的MatrixNode寫法。

## 解題策略

一.設計MatrixNode存 row、col、value與兩組指標 rowLink、colLink，整張矩陣只共用
一個 dummy head，讓同一顆節點同時掛在列與行兩條環狀鏈上。

二. 在insertTerm裡同時維護兩條環狀鏈的排序：rowLink依 (row, col)大小排序
、colLink 依 (col, row)大小排序，避免每次運算前還要另外排一次。

三. 把加法與減法收斂進addOrSub(b, sign)，用雙指標合併同座標非零項並捨棄互消
為 0 的結果；維度不合時印出錯誤訊息並回傳 Matrix(0, 0)。

四. 實作深拷貝建構子、指派運算子加 if (this == &a) return *this; 防自我賦值並
回傳 *this與 clearNodes()，確保記憶體釋放不會重複或懸空。

## 程式實作

```cpp
#include <iostream>
using namespace std;

// 節點結構 5 個欄位
struct MatrixNode {
    int row;
    int col;
    int value;
    MatrixNode* rowLink; // 列環狀串列
    MatrixNode* colLink; // 行環狀串列

    MatrixNode(int r = 0, int c = 0, int v = 0)
        : row(r), col(c), value(v), rowLink(this), colLink(this) {
    }
};

class Matrix {
private:
    int rows;
    int cols;
    MatrixNode* head;

    // 釋放所有非零節點
    void clearNodes() {
        if (!head) return;
        MatrixNode* cur = head->rowLink;
        while (cur != head) {
            MatrixNode* temp = cur;
            cur = cur->rowLink;
            delete temp;
        }
        head->rowLink = head;
        head->colLink = head;
    }

    // 同時插入列環狀串列與行環狀串列
    void insertTerm(int r, int c, int v) {
        if (v == 0) return;
        MatrixNode* newNode = new MatrixNode(r, c, v);

        // 1. 插入列環狀串列
        MatrixNode* prevRow = head;
        MatrixNode* curRow = head->rowLink;
        while (curRow != head &&(curRow->row < r || (curRow->row == r && curRow->col < c))) {
            prevRow = curRow;
            curRow = curRow->rowLink;
        }
        newNode->rowLink = curRow;
        prevRow->rowLink = newNode;

        // 2. 插入行環狀串列
        MatrixNode* prevCol = head;
        MatrixNode* curCol = head->colLink;
        while (curCol != head &&(curCol->col < c || (curCol->col == c && curCol->row < r))) {
            prevCol = curCol;
            curCol = curCol->colLink;
        }
        newNode->colLink = curCol;
        prevCol->colLink = newNode;
    }

    // 共用加減法：sign = 1 為加法，sign = -1 為減法
    Matrix addOrSub(const Matrix& b, int sign) const {
        if (rows != b.rows || cols != b.cols) {
            cout << "錯誤：矩陣維度不同，無法進行加減運算！\n";
            return Matrix(0, 0);
        }

        Matrix res(rows, cols);
        MatrixNode* pa = head->rowLink;
        MatrixNode* pb = b.head->rowLink;

        while (pa != head && pb != b.head) {
            if (pa->row == pb->row && pa->col == pb->col) {
                int sum = pa->value + sign * pb->value;
                if (sum != 0) {
                    res.insertTerm(pa->row, pa->col, sum);
                }
                pa = pa->rowLink;
                pb = pb->rowLink;
            }
            else if (pa->row < pb->row ||
                (pa->row == pb->row && pa->col < pb->col)) {
                res.insertTerm(pa->row, pa->col, pa->value);
                pa = pa->rowLink;
            }
            else {
                res.insertTerm(pb->row, pb->col, sign * pb->value);
                pb = pb->rowLink;
            }
        }

        while (pa != head) {
            res.insertTerm(pa->row, pa->col, pa->value);
            pa = pa->rowLink;
        }
        while (pb != b.head) {
            res.insertTerm(pb->row, pb->col, sign * pb->value);
            pb = pb->rowLink;
        }

        return res;
    }

public:
    Matrix(int r = 0, int c = 0) : rows(r), cols(c) {
        head = new MatrixNode();
    }

    // (c) Copy Constructor
    Matrix(const Matrix& a) : rows(a.rows), cols(a.cols) {
        head = new MatrixNode();
        for (MatrixNode* cur = a.head->rowLink; cur != a.head; cur = cur->rowLink) {
            insertTerm(cur->row, cur->col, cur->value);
        }
    }

    // 賦值A=B
    const Matrix& operator=(const Matrix& a) {
        if (this == &a) return *this;
        clearNodes();
        rows = a.rows;
        cols = a.cols;
        for (MatrixNode* cur = a.head->rowLink; cur != a.head; cur = cur->rowLink) {
            insertTerm(cur->row, cur->col, cur->value);
        }
        return *this;
    }

    // 解構子
    ~Matrix() {
        clearNodes();
        delete head;
    }

    // 加法
    Matrix operator+(const Matrix& b) const {
        return addOrSub(b, 1);
    }

    // 減法
    Matrix operator-(const Matrix& b) const {
        return addOrSub(b, -1);
    }

    // 乘法
    Matrix operator*(const Matrix& b) const {
        if (cols != b.rows) {
            cout << "錯誤：左側行數不等於右側列數，無法相乘！\n";
            return Matrix(0, 0);
        }

        Matrix res(rows, b.cols);
        MatrixNode* pa = head->rowLink;

        while (pa != head) {
            int curRow = pa->row;
            MatrixNode* rowEnd = pa;
            while (rowEnd != head && rowEnd->row == curRow) {
                rowEnd = rowEnd->rowLink;
            }

            MatrixNode* pb = b.head->colLink;
            while (pb != b.head) {
                int curCol = pb->col;
                int sum = 0;

                MatrixNode* p1 = pa;
                MatrixNode* p2 = pb;
                while (p1 != rowEnd && p2 != b.head && p2->col == curCol) {
                    if (p1->col == p2->row) {
                        sum += p1->value * p2->value;
                        p1 = p1->rowLink;
                        p2 = p2->colLink;
                    }
                    else if (p1->col < p2->row) {
                        p1 = p1->rowLink;
                    }
                    else {
                        p2 = p2->colLink;
                    }
                }

                if (sum != 0) {
                    res.insertTerm(curRow, curCol, sum);
                }

                while (pb != b.head && pb->col == curCol) {
                    pb = pb->colLink;
                }
            }

            pa = rowEnd;
        }

        return res;
    }

    // 轉置
    Matrix Transpose() const {
        Matrix res(cols, rows);
        for (MatrixNode* cur = head->colLink; cur != head; cur = cur->colLink) {
            res.insertTerm(cur->col, cur->row, cur->value);
        }
        return res;
    }

    // 輸入運算子
    friend istream& operator>>(istream& is, Matrix& m) {
        m.clearNodes();
        if (!(is >> m.rows >> m.cols)) return is;

        int r, c, v;
        while (is >> r >> c >> v) {
            if (r < 0 || c < 0) break;
            if (r < m.rows && c < m.cols && v != 0) {
                m.insertTerm(r, c, v);
            }
        }
        return is;
    }

    // 輸出運算子
    friend ostream& operator<<(ostream& os, const Matrix& m) {
        os << "矩陣維度: " << m.rows << " x " << m.cols << "\n";
        if (m.head->rowLink == m.head) {
            os << "(空矩陣 / 全零矩陣)\n";
            return os;
        }
        for (MatrixNode* cur = m.head->rowLink; cur != m.head; cur = cur->rowLink) {
            os << "(" << cur->row << ", " << cur->col << ", " << cur->value << ")\n";
        }
        return os;
    }
};

int main() {
    Matrix A, B;
    cout << "請輸入矩陣 A（輸入 row col value，輸入 -1 -1 -1 結束）：\n";
    cin >> A;

    cout << "請輸入矩陣 B（輸入 row col value，輸入 -1 -1 -1 結束）：\n";
    cin >> B;

    int choice;
    while (true) {
        cout << "\n1. 顯示 A、B\n"
            << "2. A + B\n"
            << "3. A - B\n"
            << "4. A * B\n"
            << "5. A 的轉置 (Transpose)\n"
            << "6. Exit\n"
            << "選擇功能 : ";
        if (!(cin >> choice) || choice == 6) break;

        if (choice == 1) {
            cout << "--- A ---\n" << A << "--- B ---\n" << B;
        }
        else if (choice == 2) {
            cout << "--- A + B ---\n" << (A + B);
        }
        else if (choice == 3) {
            cout << "--- A - B ---\n" << (A - B);
        }
        else if (choice == 4) {
            cout << "--- A * B ---\n" << (A * B);
        }
        else if (choice == 5) {
            cout << "--- A^T ---\n" << A.Transpose();
        }
    }
    return 0;
}
```

## 效能分析

### 時間與空間複雜度總覽

| 函式 / 運算 | 時間複雜度 | 空間複雜度 | 複雜度原因說明 |
| :--- | :--- | :--- | :--- |
| **`clearNodes`** | $O(t)$ | $O(1)$ | 走訪所有現有的非零節點並逐一釋放記憶體，只需常數個暫存指標變數。 |
| **`insertTerm`** | $O(t)$ | $O(1)$ | 需沿著對應的 `rowLink` 與 `colLink` 尋找正確的字典序插入位置，最壞情況需掃描整條列或行鏈結。 |
| **拷貝建構子** | $O(t^2)$ | $O(t)$ | 依序走訪原矩陣的 $t$ 個非零節點並呼叫 `insertTerm` 插入，每次插入最壞花費 $O(t)$，總計 $O(t^2)$；額外配置 $t$ 個新節點空間。 |
| **`operator=`** | $O(t^2)$ | $O(t)$ | 先執行 `clearNodes`（$O(t)$）清除舊資料，再將來源矩陣的 $t$ 個節點逐一複製插入（$O(t^2)$）。 |
| **`addOrSub`（加 / 減法）** | $O((t_A + t_B)^2)$ | $O(t_A + t_B)$ | 透過雙指標合併掃描 $A$ 與 $B$ 的非零項，每次將結果寫入新矩陣皆呼叫 `insertTerm`，總共最多插入 $t_A + t_B$ 項；結果矩陣最多包含 $t_A + t_B$ 個節點。 |
| **`Transpose`（轉置）** | $O(t^2)$ | $O(t)$ | 走訪原矩陣所有 $t$ 個節點，將 `(row, col)` 互換後透過 `insertTerm` 寫入轉置矩陣，每次插入最壞 $O(t)$；新矩陣需配置 $t$ 個節點空間。 |
| **乘法運算（`operator*`）** | $O((t_A \cdot t_B)^2)$ | $O(t_A \cdot t_B)$ | 最壞情況下 $A$ 與 $B$ 的非零項兩兩配對相乘並累積，結果矩陣最多產生 $t_A \cdot t_B$ 個非零節點（含暫存與插入定位開銷）。 |

### 整體複雜度結論
* **整體時間複雜度**：$O((t_A + t_B)^2)$（若計入最壞情況之矩陣乘法則為 $O((t_A \cdot t_B)^2)$），主要瓶頸在於建立結果矩陣時需反覆呼叫 `insertTerm` 維持行列雙向環狀串列的排序。
* **整體空間複雜度**：$O(t_A * t_B)$，雙環狀鏈結串列僅儲存非零元素與一個標頭節點（`head`），不需配置 $rows \times cols$ 的完整二維陣列空間。

## 測試與驗證

| 測試項目 | 測試例子（輸入資料） | 輸出結果 |
| :--- | :--- | :--- |
| **測試 1：加法 (`A + B`)** | A: `2x2`, `(0,0)=1, (1,1)=2`<br>B: `2x2`, `(0,1)=3, (1,1)=4` | `(0,0) = 1`<br>`(0,1) = 3`<br>`(1,1) = 6` |
| **測試 1：減法 (`A - B`)** | A: `2x2`, `(0,0)=1, (1,1)=2`<br>B: `2x2`, `(0,1)=3, (1,1)=4` | `(0,0) = 1`<br>`(0,1) = -3`<br>`(1,1) = -2` |
| **測試 1：乘法 (`A * B`)** | A: `2x2`, `(0,0)=1, (1,1)=2`<br>B: `2x2`, `(0,1)=3, (1,1)=4` | `(0,1) = 3`<br>`(1,1) = 8` |
| **測試 2：加法 (`A + B`)** | A: `3x3`, `(0,2)=5`<br>B: `3x3`, `(0,2)=-5, (2,0)=1` | `(2,0) = 1` |
| **測試 2：減法 (`A - B`)** | A: `3x3`, `(0,2)=5`<br>B: `3x3`, `(0,2)=-5, (2,0)=1` | `(0,2) = 10`<br>`(2,0) = -1` |
| **測試 2：乘法 (`A * B`)** | A: `3x3`, `(0,2)=5`<br>B: `3x3`, `(0,2)=-5, (2,0)=1` | `(0,0) = 5` |

### 編譯與執行指令

```bash
$ g++ main.cpp --std=c++17 -o main
$ ./main
```
## 申論及開發報告

1. **程式邏輯**
   這次在 insertTerm裡直接用 (row, col) 跟 (col, row) 維持兩條環狀鏈的順序跟上次chainnNode的比起來
   就是這次變成兩個的位址橫的和直的要去比較而不單單只有一條線上前後比就好，
   所以 addOrSub 就要像合併排序一樣用 pa、pb 雙指標用->row、column對齊同座標，
   遇到其中一邊先走完時，剩下的兩個 while就把另一邊沒處理完的節點按順序補齊。
   維度檢查直接拿 rows、cols 跟 b.rows、b.cols 比對，不用額外從節點推算。

3. **心得討論**
   一開始我一直以為 curRow 只是某列的起點，也卡在為什麼 insertTerm 還要比完row後還要比col甚至覺得走幾步會撞位址，
   後來才弄懂這份單一 head 結構裡，rowLink 跟 colLink 只是把同一顆節點的位址串成兩條環等於
   一個資料在row的那一排有個位址可以指到它在column那一排也有一個位址指到它，
   真正的差別在節點自己的欄位跟兩條鏈的先後。另外在operator= 寫 if (this == &a) return *this; 也很重要，
   不然先 clearNodes() 再讀自己會直接變成空指標，回傳 *this 則是把解參考出來的物件連結回 Matrix& 讓連續賦值能接下去。
