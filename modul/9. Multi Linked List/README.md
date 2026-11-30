### KONSEP UMUM MULTI LINKED LIST DENGAN RELASI PARENT-CHILD
Multi Linked List adalah struktur data yang mengizinkan lebih dari satu jenis hubungan antar elemen melalui pointer tambahan. Pada implementasi ini, kita memiliki tiga list yang **berdiri sendiri**:

1. List Parent – entitas utama  
2. List Child – entitas bawahan  
3. List Relasi – penghubung antara Parent dan Child (bisa 1-N atau M-N)

---

### BENTUK I – Relasi 1-N (One-to-Many) Pure  
Satu Parent memiliki banyak Child, satu Child hanya dimiliki oleh satu Parent.

<img width="1038" height="368" alt="image" src="https://user-images.githubusercontent.com/13241336/36650938-af7d7db4-1ad8-11e8-8a4d-43d83672f50f.png" />

```python
# file: multi_linked_list_1N.py
class NodeParent:
    def __init__(self, id_parent, nama):
        self.id = id_parent
        self.nama = nama
        self.first_child = None   # Head dari child milik parent ini (1-N)
        self.next = None          # Untuk linked list antar parent

class NodeChild:
    def __init__(self, id_child, data):
        self.id = id_child
        self.data = data
        self.next = None          # Child berikutnya dari parent yang sama

class MultiLinkedList_1N:
    def __init__(self):
        self.first_parent = None
        self.size = 0

    # INSERT PARENT
    def insertParent(self, id_parent, nama):
        if self.findParent(id_parent):
            print(f"[ERROR] Parent ID {id_parent} sudah ada!")
            return None
        new_parent = NodeParent(id_parent, nama)
        new_parent.next = self.first_parent
        self.first_parent = new_parent
        self.size += 1
        return new_parent

    # INSERT CHILD (1-N)
    def insertChild(self, id_parent, id_child, data):
        parent = self.findParent(id_parent)
        if not parent:
            print(f"[ERROR] Parent {id_parent} tidak ditemukan!")
            return False
        
        # Cek duplikat child di parent ini
        curr = parent.first_child
        while curr:
            if curr.id == id_child:
                print(f"[ERROR] Child ID {id_child} sudah ada di parent ini!")
                return False
            curr = curr.next
            
        new_child = NodeChild(id_child, data)
        new_child.next = parent.first_child
        parent.first_child = new_child
        return True

    # FIND PARENT
    def findParent(self, id_parent):
        curr = self.first_parent
        while curr:
            if curr.id == id_parent:
                return curr
            curr = curr.next
        return None

    # DELETE PARENT (dan semua child-nya otomatis terhapus)
    def deleteParent(self, id_parent):
        if not self.first_parent:
            return False
        if self.first_parent.id == id_parent:
            self.first_parent = self.first_parent.next
            self.size -= 1
            return True
        prev = self.first_parent
        curr = prev.next
        while curr:
            if curr.id == id_parent:
                prev.next = curr.next
                self.size -= 1
                return True
            prev = curr
            curr = curr.next
        return False

    # DELETE CHILD dari parent tertentu
    def deleteChild(self, id_parent, id_child):
        parent = self.findParent(id_parent)
        if not parent or not parent.first_child:
            return False
        if parent.first_child.id == id_child:
            parent.first_child = parent.first_child.next
            return True
        prev = parent.first_child
        curr = prev.next
        while curr:
            if curr.id == id_child:
                prev.next = curr.next
                return True
            prev = curr
            curr = curr.next
        return False

    # PRINT SEMUA
    def printAll(self):
        print("="*60)
        print("MULTI LINKED LIST – BENTUK I (Relasi 1-N)")
        print("="*60)
        if not self.first_parent:
            print("List Parent kosong.")
            return
        curr_p = self.first_parent
        while curr_p:
            print(f"Parent [{curr_p.id}] {curr_p.nama} → Child: ", end="")
            curr_c = curr_p.first_child
            if not curr_c:
                print("None", end="")
            else:
                while curr_c:
                    print(f"({curr_c.id}:{curr_c.data})", end=" → ")
                    curr_c = curr_c.next
            print("None")
            curr_p = curr_p.next
        print(f"Total Parent: {self.size}")
        print("="*60)
```
```python
# gunakan jika class diimport dari file terpisah. Contoh file "multi_linked_list_1N.py"
# from multi_linked_list_1N import MultiLinkedList_1N 

def main():
    # Membuat objek multi linked list
    ml = MultiLinkedList_1N()

    # ===== INSERT PARENT =====
    print("\n>> Menambah Parent")
    ml.insertParent("P1", "Parent Satu")
    ml.insertParent("P2", "Parent Dua")
    ml.insertParent("P3", "Parent Tiga")

    # ===== INSERT CHILD (1-N) =====
    print("\n>> Menambah Child ke masing-masing Parent")
    ml.insertChild("P1", "C1", "Data Child 1")
    ml.insertChild("P1", "C2", "Data Child 2")

    ml.insertChild("P2", "C3", "Child untuk Parent 2")

    # Parent P3 belum punya child (contoh parent kosong)

    # ===== CETAK SEMUA =====
    print("\n>> Print semua data:")
    ml.printAll()

    # ===== DELETE CHILD =====
    print("\n>> Hapus Child C2 dari Parent P1")
    ml.deleteChild("P1", "C2")
    ml.printAll()

    # ===== DELETE PARENT =====
    print("\n>> Hapus Parent P2 (beserta semua Child-nya)")
    ml.deleteParent("P2")
    ml.printAll()

if __name__ == "__main__":
    main()

```


---

### BENTUK II – Relasi 1-N dan M-N Sekaligus (Hybrid)

<img width="1038" height="368" alt="image" src="https://github.com/user-attachments/assets/fd30cbc9-aceb-4579-a9f3-0a19b5be5cfa" />

```python
# file: multi_linked_list_hybrid.py
class NodeParent:
    def __init__(self, id_parent, nama):
        self.id = id_parent
        self.nama = nama
        self.first_child_1N = None     # Relasi 1-N
        self.first_relasi_MN = None    # Head relasi M-N dari parent ini
        self.next = None

class NodeChild1N:
    def __init__(self, id_child, data):
        self.id = id_child
        self.data = data
        self.next = None

class NodeChildMN:
    def __init__(self, id_child, data):
        self.id = id_child
        self.data = data
        self.next = None               # Untuk list child global (opsional)

class NodeRelasiMN:
    def __init__(self, parent_node, child_node):
        self.parent = parent_node      # pointer ke NodeParent
        self.child = child_node        # pointer ke NodeChildMN
        self.next = None               # next relasi dari parent yang sama

class MultiLinkedList_Hybrid:
    def __init__(self):
        self.first_parent = None
        self.first_child_MN = None

    def insertParent(self, id_p, nama):
        if self.findParent(id_p): return None
        np = NodeParent(id_p, nama)
        np.next = self.first_parent
        self.first_parent = np
        return np

    def insertChild1N(self, id_parent, id_child, data):
        parent = self.findParent(id_parent)
        if not parent: return False
        nc = NodeChild1N(id_child, data)
        nc.next = parent.first_child_1N
        parent.first_child_1N = nc
        return True

    def insertChildMN(self, id_child, data):
        if self.findChildMN(id_child): return None
        nc = NodeChildMN(id_child, data)
        nc.next = self.first_child_MN
        self.first_child_MN = nc
        return nc

    def insertRelasiMN(self, id_parent, id_child):
        parent = self.findParent(id_parent)
        child = self.findChildMN(id_child)
        if not parent or not child: return False
        rel = NodeRelasiMN(parent, child)
        rel.next = parent.first_relasi_MN
        parent.first_relasi_MN = rel
        return True

    def findParent(self, id_p):
        c = self.first_parent
        while c and c.id != id_p: c = c.next
        return c

    def findChildMN(self, id_c):
        c = self.first_child_MN
        while c and c.id != id_c: c = c.next
        return c

    def printAll(self):
        print("="*70)
        print("MULTI LINKED LIST – BENTUK II (1-N + M-N Hybrid)")
        print("="*70)
        p = self.first_parent
        while p:
            print(f"Parent [{p.id}] {p.nama}")
            print("   ├── 1-N Children  : ", end="")
            c1 = p.first_child_1N
            while c1:
                print(f"({c1.id}:{c1.data})", end=" → ")
                c1 = c1.next
            print("None" if not p.first_child_1N else "")
            
            print("   └── M-N Relations : ", end="")
            r = p.first_relasi_MN
            while r:
                print(f"({r.child.id}:{r.child.data})", end=" → ")
                r = r.next
            print("None" if not p.first_relasi_MN else "")
            p = p.next
        print("="*70)
```

```python
# gunakan jika class diimport dari file terpisah. contoh file "main_multi_linked_list_hybrid.py"
# from multi_linked_list_hybrid import MultiLinkedList_Hybrid

def main():
    ml = MultiLinkedList_Hybrid()

    print("\n>> INSERT PARENT")
    ml.insertParent("P1", "Parent Satu")
    ml.insertParent("P2", "Parent Dua")
    ml.insertParent("P3", "Parent Tiga")

    print("\n>> INSERT CHILD 1-N (child langsung ke parent)")
    ml.insertChild1N("P1", "C1", "Child1 milik P1")
    ml.insertChild1N("P1", "C2", "Child2 milik P1")

    ml.insertChild1N("P2", "C3", "Child milik P2")

    # Parent P3 tidak punya child 1-N (contoh)

    print("\n>> INSERT CHILD M-N (child global)")
    ml.insertChildMN("X1", "Child X1 (global)")
    ml.insertChildMN("X2", "Child X2 (global)")
    ml.insertChildMN("X3", "Child X3 (global)")

    print("\n>> INSERT RELASI M-N (Parent ── M:N ── Child Global)")
    ml.insertRelasiMN("P1", "X1")
    ml.insertRelasiMN("P1", "X2")

    ml.insertRelasiMN("P2", "X1")
    ml.insertRelasiMN("P2", "X3")

    # P3 hanya contoh parent yang belum memiliki relasi M-N

    print("\n>> PRINT SEMUA DATA:")
    ml.printAll()


if __name__ == "__main__":
    main()

```

---

### BENTUK III-A – Relasi M-N Klasik (Dengan Node Relasi Eksplisit)

<img width="1071" height="549" alt="image" src="https://github.com/user-attachments/assets/232b9af6-8a13-42a0-b331-a26360852fc8" />

Pada bentuk III-A, relasi Many-to-Many (M-N) direpresentasikan menggunakan tiga linked list yang terpisah, yaitu List Parent, List Child, dan List Relasi.

Setiap node memiliki fungsi sebagai berikut:

1. **NodeParent**: Menyimpan data Parent dan pointer menuju Parent berikutnya.
2. **NodeChild**: Menyimpan data Child dan pointer menuju Child berikutnya.
3. **NodeRelasi**: Menyimpan hubungan antara Parent dan Child serta pointer menuju Node Relasi berikutnya.

Berbeda dengan struktur relasi per-Parent, pada bentuk ini seluruh Node Relasi disimpan dalam satu linked list global yang diakses melalui `first_relasi`.

Setiap Node Relasi memiliki tiga atribut utama:
- `parent`: Referensi menuju Node Parent.
- `child`: Referensi menuju Node Child.
- `next`: Pointer menuju Node Relasi berikutnya.

Dengan struktur tersebut, satu Parent dapat memiliki banyak relasi dan satu Child juga dapat terhubung dengan banyak Parent.

**Contoh hubungan:**

```text
Parent P1 ----\
               \
Parent P2 ------> Relasi 1 (P1, C1)
                  Relasi 2 (P1, C2)
Parent P3 ------> Relasi 3 (P2, C1)
                  Relasi 4 (P2, C3)
                  Relasi 5 (P3, C2)
```

Setiap relasi menyimpan referensi Parent dan Child yang terhubung. Data Parent maupun Child tidak perlu dibuat ulang ketika memiliki hubungan dengan node lainnya.

#### Implementasi Program

Buat file `multi_linked_list_MN_classic.py`.

```python
class NodeParent:
    def __init__(self, id, nama):
        self.id = id
        self.nama = nama
        self.next = None


class NodeChild:
    def __init__(self, id, data):
        self.id = id
        self.data = data
        self.next = None


class NodeRelasi:
    def __init__(self, parent, child):
        self.parent = parent
        self.child = child
        self.next = None


class MultiLinkedListMN:
    def __init__(self):
        self.first_parent = None
        self.first_child = None
        self.first_relasi = None

    # =========================
    # OPERASI PARENT
    # =========================

    def findParent(self, id):
        current = self.first_parent

        while current:
            if current.id == id:
                return current
            current = current.next

        return None

    def insertParent(self, id, nama):
        if self.findParent(id):
            return False

        new_node = NodeParent(id, nama)
        new_node.next = self.first_parent
        self.first_parent = new_node

        return True

    def deleteParent(self, id):
        parent = self.findParent(id)

        if not parent:
            return False

        # Hapus seluruh relasi milik Parent
        prev = None
        current = self.first_relasi

        while current:
            if current.parent == parent:
                if prev:
                    prev.next = current.next
                else:
                    self.first_relasi = current.next

                current = prev.next if prev else self.first_relasi
            else:
                prev = current
                current = current.next

        # Hapus Parent dari linked list
        prev = None
        current = self.first_parent

        while current:
            if current == parent:
                if prev:
                    prev.next = current.next
                else:
                    self.first_parent = current.next
                return True

            prev = current
            current = current.next

        return False

    # =========================
    # OPERASI CHILD
    # =========================

    def findChild(self, id):
        current = self.first_child

        while current:
            if current.id == id:
                return current
            current = current.next

        return None

    def insertChild(self, id, data):
        if self.findChild(id):
            return False

        new_node = NodeChild(id, data)
        new_node.next = self.first_child
        self.first_child = new_node

        return True

    def deleteChild(self, id):
        child = self.findChild(id)

        if not child:
            return False

        # Hapus seluruh relasi yang menggunakan Child
        prev = None
        current = self.first_relasi

        while current:
            if current.child == child:
                if prev:
                    prev.next = current.next
                else:
                    self.first_relasi = current.next

                current = prev.next if prev else self.first_relasi
            else:
                prev = current
                current = current.next

        # Hapus Child dari linked list
        prev = None
        current = self.first_child

        while current:
            if current == child:
                if prev:
                    prev.next = current.next
                else:
                    self.first_child = current.next
                return True

            prev = current
            current = current.next

        return False

    # =========================
    # OPERASI RELASI
    # =========================

    def findRelasi(self, id_parent, id_child):
        current = self.first_relasi

        while current:
            if (current.parent.id == id_parent and
                    current.child.id == id_child):
                return current

            current = current.next

        return None

    def insertRelasi(self, id_parent, id_child):
        parent = self.findParent(id_parent)
        child = self.findChild(id_child)

        if not parent or not child:
            return False

        if self.findRelasi(id_parent, id_child):
            return False

        new_node = NodeRelasi(parent, child)
        new_node.next = self.first_relasi
        self.first_relasi = new_node

        return True

    def deleteRelasi(self, id_parent, id_child):
        prev = None
        current = self.first_relasi

        while current:
            if (current.parent.id == id_parent and
                    current.child.id == id_child):

                if prev:
                    prev.next = current.next
                else:
                    self.first_relasi = current.next

                return True

            prev = current
            current = current.next

        return False

    # =========================
    # MENAMPILKAN DATA
    # =========================

    def printAll(self):
        parent = self.first_parent

        print("\n========== DATA PARENT DAN RELASI ==========")

        while parent:
            print(f"\nParent [{parent.id}] {parent.nama} -> ", end="")

            relasi = self.first_relasi
            ditemukan = False

            while relasi:
                if relasi.parent == parent:
                    print(
                        f"({relasi.child.id}: {relasi.child.data})",
                        end=" "
                    )
                    ditemukan = True

                relasi = relasi.next

            if not ditemukan:
                print("None")

            parent = parent.next

        print("\n============================================")
```

#### Penjelasan Operasi

**1. Insert Parent**

Menambahkan Parent baru ke dalam linked list Parent. Proses dilakukan dengan membuat Node Parent dan menghubungkannya ke awal list.

**2. Insert Child**

Menambahkan Child baru ke dalam linked list Child. Child disimpan secara terpisah dari Parent sehingga dapat digunakan oleh banyak Parent.

**3. Insert Relasi**

Menghubungkan Parent dengan Child yang sudah tersedia. Program terlebih dahulu mencari kedua node berdasarkan ID, kemudian membuat Node Relasi baru.

```python
new_node = NodeRelasi(parent, child)
new_node.next = self.first_relasi
self.first_relasi = new_node
```

Node Relasi menyimpan referensi menuju Parent dan Child. Seluruh Node Relasi disimpan dalam satu linked list global.

**4. Find Relasi**

Mencari hubungan antara Parent dan Child dengan menelusuri linked list Relasi. Pencarian dilakukan berdasarkan ID Parent dan ID Child.

**5. Delete Relasi**

Menghapus Node Relasi tertentu dengan mengubah pointer `next`. Data Parent dan Child tetap tersimpan.

**6. Delete Parent**

Menghapus Parent dari linked list Parent sekaligus seluruh Node Relasi yang menggunakan Parent tersebut. Child tidak ikut dihapus.

**7. Delete Child**

Menghapus Child dari linked list Child sekaligus seluruh Node Relasi yang menggunakan Child tersebut.

**8. Print All**

Menampilkan seluruh Parent beserta Child yang terhubung dengannya. Karena daftar relasi bersifat global, program perlu menelusuri linked list Relasi untuk menemukan hubungan milik setiap Parent.

#### Program Utama

Buat file `main_multi_linked_list_MN_classic.py`.

```python
from multi_linked_list_MN_classic import MultiLinkedListMN


def main():
    ml = MultiLinkedListMN()

    print(">> INSERT PARENT")
    ml.insertParent("P1", "Parent Satu")
    ml.insertParent("P2", "Parent Dua")
    ml.insertParent("P3", "Parent Tiga")

    print("\n>> INSERT CHILD")
    ml.insertChild("C1", "Child Satu")
    ml.insertChild("C2", "Child Dua")
    ml.insertChild("C3", "Child Tiga")

    print("\n>> INSERT RELASI")
    ml.insertRelasi("P1", "C1")
    ml.insertRelasi("P1", "C2")

    ml.insertRelasi("P2", "C1")
    ml.insertRelasi("P2", "C3")

    ml.insertRelasi("P3", "C2")

    print("\n>> PRINT SEMUA DATA")
    ml.printAll()

    print("\n>> DELETE RELASI P1 - C2")
    ml.deleteRelasi("P1", "C2")
    ml.printAll()

    print("\n>> DELETE CHILD C1")
    ml.deleteChild("C1")
    ml.printAll()

    print("\n>> DELETE PARENT P3")
    ml.deleteParent("P3")
    ml.printAll()


if __name__ == "__main__":
    main()
```

Jalankan program menggunakan perintah:

```bash
python main_multi_linked_list_MN_classic.py
```

---

### BENTUK III-B – Relasi M-N Modern

<img width="1064" height="560" alt="image" src="https://github.com/user-attachments/assets/c37131ab-988e-4fc7-841d-0ffcda2f3822" />

Pada bentuk III-B, relasi Many-to-Many (M-N) tetap menggunakan tiga kelompok data, yaitu Parent, Child, dan Relasi. Perbedaannya terletak pada cara penyimpanan daftar relasi.

Pada bentuk ini, setiap Parent memiliki pointer `relasi_head` yang menunjuk ke daftar relasi miliknya sendiri.

Struktur node yang digunakan:

1. **NodeParent**: Menyimpan data Parent, pointer menuju Parent berikutnya, dan pointer menuju relasi pertama miliknya.
2. **NodeChild**: Menyimpan data Child dan pointer menuju Child berikutnya.
3. **NodeRelasi**: Menyimpan referensi menuju Child dan pointer menuju Node Relasi berikutnya.

Setiap Parent memiliki linked list relasi masing-masing. Dengan demikian, pencarian Child yang dimiliki Parent dapat dilakukan langsung melalui daftar relasinya tanpa harus menelusuri seluruh daftar relasi global.

**Contoh hubungan:**

```text
Parent P1
   |
   v
Relasi 1 ---> Relasi 2 ---> Relasi 3 ---> None
   |             |             |
   v             v             v
 Child C1      Child C2      Child C3


Parent P2
   |
   v
Relasi 1 ---> Relasi 2 ---> None
   |             |
   v             v
 Child C2      Child C3
```

Pada contoh tersebut, P1 dan P2 memiliki daftar relasi masing-masing. Namun, keduanya tetap dapat menunjuk ke Node Child yang sama.

Artinya, Node Child tetap disimpan satu kali dalam linked list Child dan dapat direferensikan oleh beberapa Node Relasi.

#### Implementasi Program

Buat file `multi_linked_list_MN_modern.py`.

```python
class NodeParent:
    def __init__(self, id, nama):
        self.id = id
        self.nama = nama
        self.next = None
        self.relasi_head = None


class NodeChild:
    def __init__(self, id, data):
        self.id = id
        self.data = data
        self.next = None


class NodeRelasi:
    def __init__(self, child):
        self.child = child
        self.next = None


class MultiLinkedListMN:
    def __init__(self):
        self.first_parent = None
        self.first_child = None

    # =========================
    # OPERASI PARENT
    # =========================

    def findParent(self, id):
        current = self.first_parent

        while current:
            if current.id == id:
                return current
            current = current.next

        return None

    def insertParent(self, id, nama):
        if self.findParent(id):
            return False

        new_node = NodeParent(id, nama)
        new_node.next = self.first_parent
        self.first_parent = new_node

        return True

    def deleteParent(self, id):
        prev = None
        current = self.first_parent

        while current:
            if current.id == id:
                if prev:
                    prev.next = current.next
                else:
                    self.first_parent = current.next

                return True

            prev = current
            current = current.next

        return False

    # =========================
    # OPERASI CHILD
    # =========================

    def findChild(self, id):
        current = self.first_child

        while current:
            if current.id == id:
                return current
            current = current.next

        return None

    def insertChild(self, id, data):
        if self.findChild(id):
            return False

        new_node = NodeChild(id, data)
        new_node.next = self.first_child
        self.first_child = new_node

        return True

    def deleteChild(self, id):
        child = self.findChild(id)

        if not child:
            return False

        # Hapus relasi Child dari setiap Parent
        parent = self.first_parent

        while parent:
            prev = None
            current = parent.relasi_head

            while current:
                if current.child == child:
                    if prev:
                        prev.next = current.next
                    else:
                        parent.relasi_head = current.next

                    current = prev.next if prev else parent.relasi_head
                else:
                    prev = current
                    current = current.next

            parent = parent.next

        # Hapus Child dari linked list
        prev = None
        current = self.first_child

        while current:
            if current == child:
                if prev:
                    prev.next = current.next
                else:
                    self.first_child = current.next

                return True

            prev = current
            current = current.next

        return False

    # =========================
    # OPERASI RELASI
    # =========================

    def findRelasi(self, parent, id_child):
        current = parent.relasi_head

        while current:
            if current.child.id == id_child:
                return current

            current = current.next

        return None

    def insertRelasi(self, id_parent, id_child):
        parent = self.findParent(id_parent)
        child = self.findChild(id_child)

        if not parent or not child:
            return False

        if self.findRelasi(parent, id_child):
            return False

        new_node = NodeRelasi(child)
        new_node.next = parent.relasi_head
        parent.relasi_head = new_node

        return True

    def deleteRelasi(self, id_parent, id_child):
        parent = self.findParent(id_parent)

        if not parent:
            return False

        prev = None
        current = parent.relasi_head

        while current:
            if current.child.id == id_child:
                if prev:
                    prev.next = current.next
                else:
                    parent.relasi_head = current.next

                return True

            prev = current
            current = current.next

        return False

    # =========================
    # PENCARIAN RELASI
    # =========================

    def findChildrenOf(self, id_parent):
        parent = self.findParent(id_parent)

        if not parent:
            return []

        result = []
        current = parent.relasi_head

        while current:
            result.append(
                (current.child.id, current.child.data)
            )
            current = current.next

        return result

    def findParentsOf(self, id_child):
        result = []
        parent = self.first_parent

        while parent:
            if self.findRelasi(parent, id_child):
                result.append((parent.id, parent.nama))

            parent = parent.next

        return result

    # =========================
    # MENAMPILKAN DATA
    # =========================

    def printAll(self):
        parent = self.first_parent

        print("\n========== DATA PARENT DAN RELASI ==========")

        while parent:
            print(f"\nParent [{parent.id}] {parent.nama} -> ", end="")

            relasi = parent.relasi_head

            if not relasi:
                print("None")

            while relasi:
                child = relasi.child
                print(f"({child.id}: {child.data})", end=" ")

                relasi = relasi.next

            print()
            parent = parent.next

        print("\n============================================")
```

#### Penjelasan Operasi

**1. Insert Parent**

Menambahkan Parent ke dalam linked list Parent. Setiap Parent baru memiliki `relasi_head` bernilai `None` karena belum memiliki hubungan dengan Child.

**2. Insert Child**

Menambahkan Child ke dalam linked list Child. Data Child disimpan secara terpisah sehingga dapat digunakan oleh beberapa Parent.

**3. Insert Relasi**

Menghubungkan Parent dengan Child yang sudah tersedia.

Program mencari Parent dan Child berdasarkan ID, kemudian membuat Node Relasi baru dan memasukkannya ke awal daftar relasi milik Parent.

```python
new_node = NodeRelasi(child)
new_node.next = parent.relasi_head
parent.relasi_head = new_node
```

Perhatikan bahwa Node Relasi hanya menyimpan referensi Child. Informasi Parent sudah diketahui melalui posisi daftar relasi yang dimiliki Parent.

**4. Find Relasi**

Mencari Child tertentu pada daftar relasi milik Parent. Pencarian tidak perlu menelusuri daftar relasi Parent lainnya.

**5. Find Children Of**

Mengambil seluruh Child yang terhubung dengan Parent tertentu dengan menelusuri `relasi_head` milik Parent tersebut.

**6. Find Parents Of**

Mencari seluruh Parent yang terhubung dengan Child tertentu. Karena relasi disimpan berdasarkan Parent, pencarian dilakukan dengan menelusuri setiap Parent dan daftar relasinya.

**7. Delete Relasi**

Menghapus hubungan antara Parent dan Child tertentu dengan memperbarui pointer `next` pada daftar relasi milik Parent.

**8. Delete Parent**

Menghapus Parent dari linked list. Daftar relasi miliknya tidak lagi dapat diakses, sedangkan Child tetap tersimpan.

**9. Delete Child**

Menghapus Child dari linked list Child dan menghapus seluruh Node Relasi yang menggunakan Child tersebut dari setiap daftar relasi Parent.

**10. Print All**

Menampilkan seluruh Parent beserta Child yang terhubung dengannya. Program menelusuri setiap Parent dan daftar relasi miliknya.

#### Program Utama

Buat file `main_multi_linked_list_MN_modern.py`.

```python
from multi_linked_list_MN_modern import MultiLinkedListMN


def main():
    mn = MultiLinkedListMN()

    print(">> INSERT PARENT")
    mn.insertParent("P1", "Parent Satu")
    mn.insertParent("P2", "Parent Dua")
    mn.insertParent("P3", "Parent Tiga")

    print("\n>> INSERT CHILD")
    mn.insertChild("C1", "Child Satu")
    mn.insertChild("C2", "Child Dua")
    mn.insertChild("C3", "Child Tiga")

    print("\n>> INSERT RELASI")
    mn.insertRelasi("P1", "C1")
    mn.insertRelasi("P1", "C2")

    mn.insertRelasi("P2", "C1")
    mn.insertRelasi("P2", "C3")

    # P3 tidak memiliki relasi

    print("\n>> PRINT SEMUA DATA")
    mn.printAll()

    print("\n>> FIND CHILDREN OF P1")
    print(mn.findChildrenOf("P1"))

    print("\n>> FIND PARENTS OF C1")
    print(mn.findParentsOf("C1"))

    print("\n>> DELETE RELASI P1 - C2")
    mn.deleteRelasi("P1", "C2")
    mn.printAll()

    print("\n>> DELETE CHILD C1")
    mn.deleteChild("C1")
    mn.printAll()

    print("\n>> DELETE PARENT P3")
    mn.deleteParent("P3")
    mn.printAll()


if __name__ == "__main__":
    main()
```

Jalankan program menggunakan perintah:

```bash
python main_multi_linked_list_MN_modern.py
```

