 
## Queue: FIFO Structure dalam C++

Queue adalah struktur data linear yang bekerja dengan prinsip FIFO — First In, First Out. Data yang masuk pertama akan keluar pertama, seperti antrean di kasir.

## Operasi Dasar Queue
enqueue()
- Menambahkan elemen ke belakang (rear) queue

dequeue()

- Menghapus elemen dari depan (front) queue

isEmpty()
- Mengecek apakah queue dalam keadaan kosong

display()
- Menampilkan seluruh isi queue saat ini

## Queue dengan Array

Implementasi queue menggunakan array dengan ukuran tetap. Pada contoh ini, kode sebenarnya menggunakan pendekatan linked list — struktur yang sama dipakai untuk konsistensi.

C++ — Queue (Array-based concept)
```c++
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node* next;
};

class Queue {
private:
    Node *front, *rear;
public:
    Queue() { front = rear = NULL; }

    bool isEmpty() {
        return (front == NULL);
    }

    void enqueue(int x) {
        Node* newNode = new Node();
        newNode->data = x;
        newNode->next = NULL;
        if (rear == NULL) {
            front = rear = newNode;
        } else {
            rear->next = newNode;
            rear = newNode;
        }
        cout << "Elemen " << x << " masuk ke queue\n";
    }

    void dequeue() {
        if (isEmpty()) {
            cout << "Queue kosong\n";
            return;
        }
        Node* temp = front;
        cout << "Elemen " << temp->data << " keluar dari queue\n";
        front = front->next;
        if (front == NULL) rear = NULL;
        delete temp;
    }

    void display() {
        if (isEmpty()) { cout << "Queue kosong\n"; return; }
        Node* temp = front;
        cout << "Isi Queue: ";
        while (temp != NULL) {
            cout << temp->data << " ";
            temp = temp->next;
        }
        cout << endl;
    }
};

int main() {
    Queue q;
    q.enqueue(5);
    q.enqueue(15);
    q.enqueue(25);
    q.display();
    q.dequeue();
    q.display();
    return 0;
}
```
Output

![](img/1.png)

## Queue dengan Linked List

Implementasi dinamis menggunakan linked list — tidak memiliki batas ukuran tetap. Memori dialokasikan secara dinamis saat dibutuhkan.

C++ — Queue (Linked List)

```c++
#include <iostream>
using namespace std;

struct Node {
    int   data;
    Node* next;
};

class Queue {
private:
    Node* front;
    Node* rear;

public:
    Queue() {
        front = rear = NULL;
    }

    bool isEmpty() {
        return (front == NULL);
    }

    void enqueue(int x) {
        Node* newNode = new Node();
        newNode->data = x;
        newNode->next = NULL;
        if (rear == NULL) {
            front = rear = newNode;
        } else {
            rear->next = newNode;
            rear       = newNode;
        }
        cout << "Elemen " << x << " masuk ke queue\n";
    }

    void dequeue() {
        if (isEmpty()) {
            cout << "Queue kosong\n";
            return;
        }
        Node* temp = front;
        cout << "Elemen " << temp->data << " keluar dari queue\n";
        front = front->next;
        if (front == NULL) rear = NULL;
        delete temp;
    }

    void display() {
        if (isEmpty()) {
            cout << "Queue kosong\n";
            return;
        }
        Node* temp = front;
        cout << "Isi Queue: ";
        while (temp != NULL) {
            cout << temp->data << " ";
            temp = temp->next;
        }
        cout << endl;
    }
};

int main() {
    Queue q;
    q.enqueue(5);
    q.enqueue(15);
    q.enqueue(25);
    q.display();
    q.dequeue();
    q.display();
    return 0;
}
```

Output

![](img/2.png)



## Penjelasan Komponen
front

- Pointer ke elemen pertama. Digunakan saat dequeue() — elemen ini yang keluar duluan.

rear
- Pointer ke elemen terakhir. Digunakan saat enqueue() — elemen baru disisipkan di sini.

enqueue(x)
- Buat node baru → tautkan ke rear → geser rear ke node baru.

dequeue()
- Simpan front → geser front ke node berikutnya → hapus node lama dari memori.