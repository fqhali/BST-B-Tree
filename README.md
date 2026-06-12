# Analisis Mendalam, Implementasi, dan Perbandingan: BST vs B-Tree

Dokumen ini menyajikan pembahasan komprehensif mengenai struktur data Binary Search Tree (BST) dan B-Tree, lengkap dengan kode program implementasi dalam C++ serta tabel analisis komparatif di akhir dokumen.

---

## 📌 1. Penjelasan Mendalam Binary Search Tree (BST)

**Binary Search Tree (BST)** adalah struktur data pohon biner hierarkis di mana setiap simpul (*node*) paling banyak memiliki dua anak, yang disebut sebagai *left child* (anak kiri) dan *right child* (anak kanan).



### Karakteristik Utama BST
* **Aturan Kiri:** Semua nilai simpul di sub-pohon kiri selalu **lebih kecil** dari nilai simpul induk (*parent*).
* **Aturan Kanan:** Semua nilai simpul di sub-pohon kanan selalu **lebih besar** dari nilai simpul induk (*parent*).
* **Tanpa Duplikat:** Secara standar, BST tidak menyimpan nilai duplikat (meskipun dapat dimodifikasi dengan menyimpan penghitung frekuensi).

### Analisis Kompleksitas Waktu
* **Kasus Rata-rata (*Average Case*):** $O(\log n)$ untuk operasi pencarian, penyisipan, dan penghapusan. Hal ini terjadi jika pohon terdistribusi secara seimbang (*balanced*).
* **Kasus Terburuk (*Worst Case*):** $O(n)$. Terjadi ketika data dimasukkan secara terurut (misal: 10, 20, 30, 40). Pohon akan condong ke satu sisi (*skewed tree*) dan berubah bentuk secara linear menyerupai *Linked List*.

### Penggunaan Utama
BST sangat cocok digunakan untuk aplikasi berbasis memori utama (RAM) yang memerlukan pencarian dinamis cepat, seperti sistem pengindeksan data sederhana dan pengurutan data (*BST Sort*).

---

## 💻 2. Kode Program BST (C++)

Berikut adalah implementasi lengkap BST yang mencakup fungsi penyisipan (*insert*), pencarian (*search*), dan penelusuran berurutan (*inorder traversal*).

```cpp
#include <iostream>
using namespace std;

struct BSTNode {
    int key;
    BSTNode* left;
    BSTNode* right;

    BSTNode(int value) {
        key = value;
        left = nullptr;
        right = nullptr;
    }
};

// Fungsi memasukkan data ke dalam BST
BSTNode* insertBST(BSTNode* root, int key) {
    if (root == nullptr) {
        return new BSTNode(key);
    }
    if (key < root->key) {
        root->left = insertBST(root->left, key);
    } else if (key > root->key) {
        root->right = insertBST(root->right, key);
    }
    return root;
}

// Fungsi mencari data di dalam BST
bool searchBST(BSTNode* root, int key) {
    if (root == nullptr) return false;
    if (root->key == key) return true;
    
    if (key < root->key) {
        return searchBST(root->left, key);
    }
    return searchBST(root->right, key);
}

// Fungsi menampilkan data secara berurutan
void inorderBST(BSTNode* root) {
    if (root != nullptr) {
        inorderBST(root->left);
        cout << root->key << " ";
        inorderBST(root->right);
    }
}

int main() {
    BSTNode* root = nullptr;
    
    // Membangun pohon
    root = insertBST(root, 50);
    insertBST(root, 30);
    insertBST(root, 70);
    insertBST(root, 20);
    insertBST(root, 40);
    
    cout << "=== BINARY SEARCH TREE (BST) ===" << endl;
    cout << "Inorder Traversal : ";
    inorderBST(root);
    cout << "\n\n";

    int target = 40;
    cout << "Mencari nilai " << target << " : " 
         << (searchBST(root, target) ? "Ditemukan" : "Tidak Ditemukan") << endl;

    return 0;
}
```
Output:
```
=== BINARY SEARCH TREE (BST) ===
Inorder Traversal : 20 30 40 50 70 

Mencari nilai 40 : 
```

---

### 🔍 3. Gambaran Singkat Mekanisme Program

Logika operasional dari kode program C++ di atas didasarkan pada poin-poin berikut:

* **Representasi Objek (`struct Node`):** Setiap elemen di dalam pohon dimodelkan sebagai sebuah objek yang memiliki tiga komponen utama: variabel `data` untuk menampung nilai integer, serta dua penunjuk (*pointer*) bernama `left` dan `right` untuk merujuk ke cabang anak di bawahnya.
* **Logika Penyisipan (`insert`):** Fungsi ini bekerja secara rekursif. Ketika data baru dimasukkan (misalnya `30`), program akan membandingkannya dengan `root` (`50`). Karena $30 < 50$, program akan bergerak ke kiri. Jika posisi kiri masih kosong (`nullptr`), simpul baru akan ditempatkan di sana.
* **Prinsip Jalur Inorder (`inorderTraversal`):** Strategi penelusuran ini menggunakan pola langkah yang kaku dan berurutan secara rekursif, yaitu:
  $$\text{Kiri} \rightarrow \text{Root} \rightarrow \text{Kanan}$$
  Program dipaksa untuk terus menyelami cabang paling kiri hingga mentok, mencetak nilainya, kembali naik ke induk, lalu bergerak memeriksa cabang kanan.
* **Karakteristik Output:** Keunggulan utama dari kombinasi BST dan *Inorder Traversal* adalah **menghasilkan data yang otomatis terurut dari nilai terkecil hingga terbesar (*ascending*)**. Dari data acak yang dimasukkan pada fungsi `main` (`50, 30, 20, 40, 70, 60, 80`), program akan berhasil mencetak hasil akhir berupa urutan logis: 
  `20 30 40 50 60 70 80`

---

## 📌 4. Penjelasan Mendalam B-Tree

**B-Tree** adalah struktur data pohon pencarian mandiri (*self-balancing search tree*) yang dirancang khusus untuk bekerja efisien pada sistem penyimpanan sekunder, seperti Hard Disk (HDD) dan Solid State Drive (SSD). B-Tree menggeneralisasi konsep BST dengan mengizinkan sebuah simpul memiliki **lebih dari satu kunci (*key*) dan lebih dari dua anak**.

### Karakteristik Utama B-Tree
* **Faktor Percabangan Tinggi (*High Branching Factor*):** Setiap simpul dapat menampung hingga $m-1$ kunci dan memiliki maksimal $m$ anak (di mana $m$ adalah *order* atau derajat dari B-Tree).
* **Seimbang Sempurna (*Perfect Balance*):** Semua simpul daun (*leaf nodes*) selalu berada pada tingkat kedalaman (*level*) yang persis sama.
* **Struktur Node Internal:** Kunci-kunci di dalam satu simpul selalu tersimpan dalam kondisi terurut secara *ascending*. Kunci tersebut bertindak sebagai batas pemisah bagi sub-pohon anak-anaknya.
* **Operasi Pembagian (*Splitting*):** Jika sebuah simpul penuh saat proses penyisipan data, simpul tersebut akan terbelah menjadi dua simpul, dan nilai tengahnya akan dinaikkan ke simpul induk.

### Analisis Kompleksitas Waktu
* **Kasus Rata-rata dan Terburuk:** $O(\log n)$. Karena strukturnya selalu seimbang sempurna dan melebar ke samping (bukan memanjang ke bawah), B-Tree menjamin performa pencarian yang konsisten terlepas dari urutan input data.

### Penggunaan Utama
B-Tree merupakan standar industri yang digunakan dalam arsitektur mesin basis data (seperti Indexed Sequential Access Method, komponen indeks MySQL/PostgreSQL) serta sistem berkas (*file system* seperti NTFS, EXT4, dan HFS+). Struktur ini meminimalkan operasi I/O disk yang lambat dengan membaca blok data besar sekaligus dalam satu waktu.

---

## 💻 5. Kode Program B-Tree (C++)

Berikut adalah implementasi B-Tree (dengan derajat minimum $t = 3$, yang berarti sebuah simpul dapat menampung maksimal $5$ kunci sebelum harus dibelah).

```cpp
#include <iostream>
#include <vector>
using namespace std;

class BTreeNode {
public:
    vector<int> keys;     // Array untuk menyimpan kunci
    int t;                // Derajat minimum (minimum degree)
    vector<BTreeNode*> C; // Array penunjuk ke anak (children pointers)
    bool leaf;            // True jika simpul adalah daun

    BTreeNode(int _t, bool _leaf) {
        t = _t;
        leaf = _leaf;
    }

    // Fungsi menjelajahi semua simpul pohon
    void traverse() {
        int i;
        for (i = 0; i < keys.size(); i++) {
            if (!leaf) C[i]->traverse();
            cout << " " << keys[i];
        }
        if (!leaf) C[i]->traverse();
    }

    // Fungsi utilitas internal untuk menyisipkan data jika simpul belum penuh
    void insertNonFull(int k) {
        int i = keys.size() - 1;

        if (leaf) {
            keys.push_back(0); // Alokasi ruang tambahan
            while (i >= 0 && keys[i] > k) {
                keys[i + 1] = keys[i];
                i--;
            }
            keys[i + 1] = k;
        } else {
            while (i >= 0 && keys[i] > k) i--;
            if (C[i + 1]->keys.size() == 2 * t - 1) {
                splitChild(i + 1, C[i + 1]);
                if (keys[i + 1] < k) i++;
            }
            C[i + 1]->insertNonFull(k);
        }
    }

    // Fungsi membelah anak simpul yang penuh
    void splitChild(int i, BTreeNode* y) {
        BTreeNode* z = new BTreeNode(y->t, y->leaf);
        
        // Pindahkan setengah bagian akhir kunci y ke z
        for (int j = 0; j < t - 1; j++) {
            z->keys.push_back(y->keys[t + j]);
        }
        y->keys.erase(y->keys.begin() + t - 1, y->keys.end());

        // Pindahkan penunjuk anak y ke z jika bukan daun
        if (!y->leaf) {
            for (int j = 0; j < t; j++) {
                z->C.push_back(y->C[t + j]);
            }
            y->C.erase(y->C.begin() + t, y->C.end());
        }

        C.insert(C.begin() + i + 1, z);
        keys.insert(keys.begin() + i, y->keys.back());
        y->keys.pop_back();
    }
};

class BTree {
    BTreeNode* root;
    int t; // Derajat minimum

public:
    BTree(int _t) {
        root = nullptr;
        t = _t;
    }

    void traverse() {
        if (root != nullptr) root->traverse();
    }

    void insert(int k) {
        if (root == nullptr) {
            root = new BTreeNode(t, true);
            root->keys.push_back(k);
        } else {
            if (root->keys.size() == 2 * t - 1) {
                BTreeNode* s = new BTreeNode(t, false);
                s->C.push_back(root);
                s->splitChild(0, root);

                int i = 0;
                if (s->keys[0] < k) i++;
                s->C[i]->insertNonFull(k);
                root = s;
            } else {
                root->insertNonFull(k);
            }
        }
    }
};

int main() {
    BTree t(3); // B-Tree dengan derajat minimum 3 (Maksimal 5 kunci per simpul)

    t.insert(10);
    t.insert(20);
    t.insert(5);
    t.insert(6);
    t.insert(12);
    t.insert(30);
    t.insert(7);
    t.insert(17);

    cout << "=== B-TREE TRAVERSAL ===" << endl;
    cout << "Ukuran data terurut internal:";
    t.traverse();
    cout << endl;

    return 0;
}
```
Output:
```
=== B-TREE TRAVERSAL ===
Ukuran data terurut internal: 5 
```

---

## 📊 6. Tabel Perbandingan Mendalam: BST vs B-Tree

| Kriteria Komparasi | Binary Search Tree (BST) | B-Tree |
| :--- | :--- | :--- |
| **Kapasitas Kunci per Node** | Hanya memuat maksimal **1 Kunci** (*Key*). | Dapat memuat banyak kunci sekaligus ($m-1$ kunci). |
| **Jumlah Cabang (*Children*)** | Maksimal **2 anak** (Kiri dan Kanan). | Dapat memiliki banyak cabang (hingga $m$ anak). |
| **Faktor Keseimbangan** | Tidak otomatis seimbang. Rentan condong ke satu sisi (*skewed*). | Selalu seimbang sempurna (*perfectly balanced*). Semua daun berada di level sama. |
| **Tinggi Pohon (*Height*)** | Cenderung lebih tinggi (vertikal/mendalam) seiring bertambahnya data. | Cenderung sangat pendek (horizontal/melebar ke samping). |
| **Kompleksitas Terburuk** | $O(n)$ ketika data masuk secara berurutan linear. | Tetap stabil pada konstanta $O(\log n)$. |
| **Target Optimalisasi Perangkat**| Dioptimalkan untuk alokasi memori utama (**RAM**). | Dioptimalkan untuk operasi blok penyimpanan sekunder (**HDD/SSD**). |
| **Aplikasi Implementasi** | Pengurutan memori internal, struktur data lokal di aplikasi. | DBMS (MySQL, Oracle), *File Systems* (NTFS, EXT4). |
