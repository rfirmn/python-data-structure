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

Pada relasi Many-to-Many (M-N), satu Parent dapat terhubung dengan banyak Child, dan satu Child juga dapat terhubung dengan banyak Parent.

Untuk merepresentasikan hubungan tersebut, digunakan tiga jenis node:

1. **NodeParent**: Menyimpan data Parent dan memiliki pointer menuju daftar relasinya.
2. **NodeChild**: Menyimpan data Child.
3. **NodeRelasi**: Menyimpan hubungan antara satu Parent dengan satu Child.

Node Relasi menjadi penghubung antara Parent dan Child. Setiap Parent memiliki `relasi_head` yang menunjuk ke relasi pertama miliknya. Selanjutnya, setiap Node Relasi memiliki `next` untuk menunjuk ke relasi berikutnya.

Dengan struktur ini, satu Child dapat dihubungkan dengan beberapa Parent tanpa harus membuat salinan Node Child.

**Contoh ilustrasi hubungan:**

```text
Parent P1                 Parent P2
    |                         |
    v                         v
 Relasi 1                  Relasi 1
    |                         |
    v                         v
 Child C1                  Child C1
    |
    v
 Child C2                  Child C3
```

Pada ilustrasi tersebut, Child C1 terhubung dengan Parent P1 dan P2. Artinya, satu Child dapat memiliki hubungan dengan lebih dari satu Parent.

#### Implementasi Program

Buat file `multi_linked_list_MN_classic.py`.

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
        prev = None
        current = self.first_child

        while current:
            if current.id == id:
                if prev:
                    prev.next = current.next
                else:
                    self.first_child = current.next

                # Hapus semua relasi yang menggunakan Child
                parent = self.first_parent

                while parent:
                    self.deleteRelasi(parent.id, id)
                    parent = parent.next

                return True

            prev = current
            current = current.next

        return False

    # =========================
    # OPERASI RELASI
    # =========================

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

    def findRelasi(self, parent, id_child):
        current = parent.relasi_head

        while current:
            if current.child.id == id_child:
                return current

            current = current.next

        return None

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
    # MENAMPILKAN DATA
    # =========================

    def printAll(self):
        parent = self.first_parent

        while parent:
            print(f"Parent [{parent.id}] {parent.nama} -> ", end="")

            relasi = parent.relasi_head

            if not relasi:
                print("None")

            while relasi:
                child = relasi.child
                print(f"({child.id}: {child.data})", end=" ")
                relasi = relasi.next

            print()
            parent = parent.next
```

#### Penjelasan Operasi

**1. Insert Parent**

Menambahkan Parent baru ke dalam linked list. Sebelum ditambahkan, program memeriksa apakah ID sudah digunakan.

```python
new_node = NodeParent(id, nama)
new_node.next = self.first_parent
self.first_parent = new_node
```

Node baru diletakkan di awal linked list dan menjadi `first_parent`.

**2. Insert Child**

Menambahkan Child ke dalam linked list Child. Prosesnya sama seperti penambahan Parent, tetapi data disimpan pada `first_child`.

**3. Insert Relasi**

Menghubungkan Parent dengan Child yang sudah tersedia.

```python
parent = self.findParent(id_parent)
child = self.findChild(id_child)
```

Setelah kedua node ditemukan, dibuat Node Relasi baru yang menyimpan referensi Child.

```python
new_node = NodeRelasi(child)
new_node.next = parent.relasi_head
parent.relasi_head = new_node
```

Node Relasi baru diletakkan di awal daftar relasi milik Parent.

**4. Find Relasi**

Mencari apakah suatu Parent sudah memiliki hubungan dengan Child tertentu. Pencarian dilakukan dengan menelusuri daftar relasi milik Parent.

**5. Delete Relasi**

Menghapus hubungan antara Parent dan Child tanpa menghapus data Parent maupun Child.

Penghapusan dilakukan dengan mengubah pointer `next` dari node sebelumnya. Jika relasi yang dihapus berada di posisi pertama, `relasi_head` diperbarui.

**6. Delete Parent**

Menghapus Parent dari linked list. Relasi milik Parent tersebut otomatis tidak lagi dapat diakses. Data Child tidak ikut dihapus karena dapat digunakan oleh Parent lain.

**7. Delete Child**

Menghapus Child dari linked list sekaligus menghapus seluruh relasi yang menggunakan Child tersebut. Hal ini diperlukan agar tidak ada relasi yang menunjuk ke Child yang sudah dihapus.

**8. Print All**

Menampilkan seluruh Parent beserta Child yang terhubung dengannya. Proses dilakukan dengan menelusuri linked list Parent, kemudian menelusuri daftar relasi setiap Parent.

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

    # P3 tidak memiliki relasi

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

Bentuk III-B menggunakan pendekatan yang berbeda dari bentuk III-A. Jika bentuk sebelumnya menggunakan node dan pointer secara eksplisit, bentuk ini menggunakan struktur data bawaan Python, yaitu `dictionary` dan `set`.

Pendekatan ini membuat pengelolaan relasi M-N menjadi lebih sederhana karena tidak perlu membuat Node Parent, Node Child, dan Node Relasi secara manual.

Struktur penyimpanannya terdiri dari tiga bagian:

1. **Parents**: Dictionary untuk menyimpan data Parent.
2. **Children**: Dictionary untuk menyimpan data Child.
3. **Relasi**: Dictionary yang menyimpan hubungan antara Parent dan kumpulan ID Child menggunakan Set.

Contoh struktur data:

```python
parents = {
    "P1": "Parent Satu",
    "P2": "Parent Dua"
}

children = {
    "C1": "Child Satu",
    "C2": "Child Dua",
    "C3": "Child Tiga"
}

relasi = {
    "P1": {"C1", "C2"},
    "P2": {"C1", "C3"}
}
```

Dari struktur tersebut dapat diketahui:

- P1 memiliki hubungan dengan C1 dan C2.
- P2 memiliki hubungan dengan C1 dan C3.
- C1 memiliki hubungan dengan P1 dan P2.

Penggunaan `set` bertujuan agar satu Parent tidak memiliki relasi duplikat dengan Child yang sama.

Perlu diperhatikan bahwa bentuk ini merupakan alternatif representasi relasi M-N berbasis Hash, bukan implementasi linked list berbasis node seperti bentuk III-A.

#### Implementasi Program

Buat file `multi_linked_list_MN_modern.py`.

```python
class MultiLinkedListMN:
    def __init__(self):
        self.parents = {}
        self.children = {}
        self.relasi = {}

    # =========================
    # OPERASI PARENT
    # =========================

    def insertParent(self, id, nama):
        if id in self.parents:
            return False

        self.parents[id] = nama
        self.relasi[id] = set()

        return True

    def findParent(self, id):
        return self.parents.get(id)

    def deleteParent(self, id):
        if id not in self.parents:
            return False

        del self.parents[id]
        del self.relasi[id]

        return True

    # =========================
    # OPERASI CHILD
    # =========================

    def insertChild(self, id, data):
        if id in self.children:
            return False

        self.children[id] = data

        return True

    def findChild(self, id):
        return self.children.get(id)

    def deleteChild(self, id):
        if id not in self.children:
            return False

        del self.children[id]

        for child_set in self.relasi.values():
            child_set.discard(id)

        return True

    # =========================
    # OPERASI RELASI
    # =========================

    def insertRelasi(self, id_parent, id_child):
        if id_parent not in self.parents:
            return False

        if id_child not in self.children:
            return False

        if id_child in self.relasi[id_parent]:
            return False

        self.relasi[id_parent].add(id_child)

        return True

    def deleteRelasi(self, id_parent, id_child):
        if id_parent not in self.relasi:
            return False

        if id_child not in self.relasi[id_parent]:
            return False

        self.relasi[id_parent].remove(id_child)

        return True

    # =========================
    # PENCARIAN RELASI
    # =========================

    def findChildrenOf(self, id_parent):
        if id_parent not in self.relasi:
            return []

        return [
            (id, self.children[id])
            for id in self.relasi[id_parent]
        ]

    def findParentsOf(self, id_child):
        result = []

        for id_parent, child_set in self.relasi.items():
            if id_child in child_set:
                result.append(
                    (id_parent, self.parents[id_parent])
                )

        return result

    # =========================
    # MENAMPILKAN DATA
    # =========================

    def printAll(self):
        for id_parent, nama in self.parents.items():
            print(f"Parent [{id_parent}] {nama} -> ", end="")

            child_set = self.relasi[id_parent]

            if not child_set:
                print("None")
                continue

            for id_child in child_set:
                print(
                    f"({id_child}: {self.children[id_child]})",
                    end=" "
                )

            print()

        print(
            f"\nTotal Parent: {len(self.parents)} | "
            f"Total Child: {len(self.children)}"
        )
```

#### Penjelasan Operasi

**1. Insert Parent**

Data Parent disimpan menggunakan dictionary dengan ID sebagai key dan nama sebagai value.

```python
self.parents[id] = nama
self.relasi[id] = set()
```

Set kosong dibuat untuk menampung Child yang nantinya terhubung dengan Parent tersebut.

**2. Insert Child**

Data Child disimpan ke dalam dictionary `children`. ID digunakan sebagai key sehingga data dapat dicari secara langsung.

**3. Insert Relasi**

Relasi dibuat dengan menambahkan ID Child ke dalam set milik Parent.

```python
self.relasi[id_parent].add(id_child)
```

Berbeda dengan III-A yang membuat Node Relasi baru, bentuk ini cukup menambahkan ID Child ke dalam Set.

**4. Find Children Of**

Mencari seluruh Child yang terhubung dengan Parent tertentu. Program mengambil kumpulan ID Child dari dictionary relasi, kemudian mencari data Child berdasarkan ID tersebut.

**5. Find Parents Of**

Mencari seluruh Parent yang memiliki hubungan dengan Child tertentu. Program menelusuri seluruh relasi dan memeriksa apakah ID Child terdapat dalam set milik Parent.

**6. Delete Relasi**

Menghapus hubungan antara Parent dan Child menggunakan metode `remove()` pada Set. Data Parent dan Child tetap tersimpan.

**7. Delete Parent**

Menghapus data Parent sekaligus seluruh relasi miliknya. Data Child tidak ikut terhapus.

**8. Delete Child**

Menghapus data Child dari dictionary dan menghapus ID Child tersebut dari seluruh Set relasi.

**9. Print All**

Menampilkan seluruh Parent beserta Child yang terhubung dengannya dengan melakukan iterasi terhadap dictionary dan Set.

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

**Catatan:** Urutan Child yang ditampilkan pada bentuk III-B tidak dijamin sama dengan urutan penambahan karena menggunakan struktur data `set`.
