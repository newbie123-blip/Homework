# 41443153

# 作業三：多項式的Link List方法

## 解題說明

把上次的多項式作業改成用Link List的方式讓資料間互相連接。

## 解題策略

1.把老師之前教過的的ChainNode跟Chain類別放進來並將原本chainNode的data改成coef和新增一個int exp用於存指標。

2.加入Iterator迭代器用於後續走訪各個資料之間。

3.將push寫好降冪排序以便後續動作的進行。

4.新增show功能讓使用者可以看到明確的輸出結果。

## 程式實作

以下為主要程式碼：

```cpp
#include <iostream>
#include <cmath>
using namespace std;

template<class T>
class chain;

template<class T>
class ChainIterator;

template<class T>
class Polynomial;

template<class T>
class chainNode {
    friend chain<T>;
    friend class ChainIterator<T>;
    friend class Polynomial<T>;
private:
    T coef;
    int exp;
    chainNode<T>* link = nullptr;
public:
    chainNode() {}
    chainNode(const T& coef) { this->coef = coef; }
    chainNode(const T& coef, const int& exp, chainNode<T>* link) {
        this->coef = coef;
        this->exp = exp;
        this->link = link;
    }
};

template<class T>
class ChainIterator {
private:
    chainNode<T>* current;
public:
    ChainIterator(chainNode<T>* startNode = nullptr) {
        current = startNode;
    }

    chainNode<T>& operator*() const { return *current; }
    chainNode<T>* operator->() const { return current; }

    ChainIterator& operator++() {
        current = current->link;
        return *this;
    }

    ChainIterator operator++(int) {
        ChainIterator old = *this;
        current = current->link;
        return old;
    }

    bool operator!=(const ChainIterator& right) const {
        return current != right.current;
    }

    bool operator==(const ChainIterator& right) const {
        return current == right.current;
    }
};

template<class T>
class chain {
    friend ChainIterator<T>;
    friend class Polynomial<T>;
private:
    chainNode<T>* first;
public:
    chain() {
        first = new chainNode<T>();
        first->link = first;
    }
    ~chain() {
        chainNode<T>* curr = first->link;
        while (curr != first) {
            chainNode<T>* next = curr->link;
            delete curr;
            curr = next;
        }
        delete first;
    }

    chain(const chain<T>& other) {
        first = new chainNode<T>();
        first->link = first;                      //拷貝建構子
        chainNode<T>* last = first;
        for (ChainIterator<T> it = other.Begin(); it != other.End(); ++it) {
            last->link = new chainNode<T>(it->coef, it->exp, first);  
            last = last->link;
        }
    }

    ChainIterator<T> Begin() const { return ChainIterator<T>(first->link); }
    ChainIterator<T> End() const { return ChainIterator<T>(first); }

    bool empty() const {
        return first->link == first;
    }
};

template<class T>
class Polynomial {
private:
    chain<T> data;
public:
    void push(const T& coef, const int& exp) {
        chainNode<T>* beforenode = data.first;
        chainNode<T>* currnode = data.first->link;
        if (data.empty()) {
            data.first->link = new chainNode<T>(coef, exp, data.first->link);
        }
        else {
            while (currnode != data.first && currnode->exp > exp) {
                beforenode = currnode;                             //找小於自己指數的位置
                currnode = currnode->link;
            }
            if (currnode != data.first && currnode->exp == exp) {                //判斷指數相等的情況
                T check = currnode->coef + coef;
                if (check != 0) {                                    //相加等於=0的話刪除沒有則係數相加
                    currnode->coef += coef;
                }
                else {
                    beforenode->link = currnode->link;
                    delete currnode;
                }
            }
            else {
                chainNode<T>* addnode = new chainNode<T>(coef, exp, currnode);
                beforenode->link = addnode;
            }
        }
    }

    Polynomial<T> add(const Polynomial<T>& otherchain) const {
        Polynomial temp;
        chainNode<T>* currnode = data.first->link;
        while (currnode != data.first) {
            temp.push(currnode->coef, currnode->exp);      //先將自己讀進去temp
            currnode = currnode->link;
        }
        currnode = otherchain.data.first->link;                       //切換成另一個新的資料
        while (currnode != otherchain.data.first) {
            temp.push(currnode->coef, currnode->exp);      //再把要加的chain讀進去temp;
            currnode = currnode->link;
        }
        return temp;
    }

    Polynomial<T> mult(const Polynomial<T>& otherchain) const {
        Polynomial<T> temp;
        for (ChainIterator<T> i = data.Begin(); i != data.End(); i++) {                            //被乘數
            for (ChainIterator<T> j = otherchain.data.Begin(); j != otherchain.data.End(); j++) {  //乘數
                temp.push(i->coef * j->coef, i->exp + j->exp);
            }
        }
        return temp;
    }

    double Eval(double x) {
        double sum = 0;
        for (ChainIterator<T> i = data.Begin(); i != data.End(); i++) {
            sum += i->coef * pow(x, i->exp);
        }
        return sum;
    }
    void show() {
        if (data.empty()) {
            cout << "0\n";
        }
        else {
            bool isfirst = true;
            for (ChainIterator<T> i = data.Begin(); i != data.End(); i++) {
                if (!isfirst && i->coef > 0) cout << " + ";
                cout << i->coef << "x^" << i->exp;
                isfirst = false;
            }
            cout << "\n";
        }
    }
};

int main() {
    Polynomial<int> a, b, c;
    int x, y, t;
    cout << "輸入a有多少係數 : ";
    cin >> t;
    while (t--) {
        cout << "輸入係數、指數 : ";
        cin >> x >> y;
        a.push(x, y);
    }
    cout << "\n";
    cout << "輸入b有多少係數 : ";
    cin >> t;
    while (t--) {
        cout << "輸入係數、指數 : ";
        cin >> x >> y;
        b.push(x, y);
    }
    cout << "\n";

    while (1) {
        int num;
        cout << "1.顯示a、b\n";
        cout << "2.a+b\n";
        cout << "3.a*b\n";
        cout << "4.給值\n";
        cout << "5.Exit\n";
        cout << "選擇功能 : ";
        cin >> num;
        if (num == 1) {
            a.show();
            b.show();
        }
        else if (num == 2) {
            a.add(b).show();
        }
        else if (num == 3) {
            a.mult(b).show();
        }
        else if (num == 4) {
            int temp;
            cout << "輸入你要給的值 : ";
            cin >> temp;
            cout << "a帶入值等於" << a.Eval(temp) << "\n";
            cout << "b帶入值等於" << b.Eval(temp) << "\n";
        }
        else if (num == 5) {
            break;
        }
    }

    return 0;
}

```

## 效能分析

* **時間複雜度**：O(m^2n^2) 詳細: Iteratorc花費O(1)、push函式花費O(n)、拷貝建構子花費O(n^2)、add函式花費O((m+n)^2)、mult函式花費O(m^2n^2)、Eval花費O(n)。
* **空間複雜度**：O(mn) 詳細: Iteratorc花費O(1)、push函式花費O(1)、拷貝建構子花費O(n)、add函式花費O(m+n)、mult函式花費O(mn)、Eval花費O(1)。
* 
## 測試與驗證

### 測試案例

| 測試案例 | 輸入參數 $S$ | 預期輸出 | 實際輸出 |
| :--- | :--- | :--- | :--- |
| 測試一 | $S = \{\}$ | `{ () }` | `{ () }` |
| 測試二 | $S = \{a\}$ | `{ () (a) }` | `{ () (a) }` |
| 測試三 | $S = \{a, b\}$ | `{ () (b) (a) (a,b) }` | `{ () (b) (a) (a,b) }` |
| 測試四 | $S = \{a, b, c\}$ | `{ () (c) (b) (b,c) (a) (a,c) (a,b) (a,b,c) }` | `{ () (c) (b) (b,c) (a) (a,c) (a,b) (a,b,c) }` |

### 編譯與執行指令

```bash
$ g++ -std=c++17 -o powerset powerset.cpp
$ ./powerset
{ () (c) (b) (b,c) (a) (a,c) (a,b) (a,b,c) }
```

## 結論

1. 
2. 
3. 

## 申論及開發報告

### 選擇遞迴的原因



1. **邏輯寫起來最順**
   

2. **不用手動寫複雜的迴圈控制**
  

3. **比較省記憶體**
   

