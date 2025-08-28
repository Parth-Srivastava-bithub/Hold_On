### **1️⃣ Prepare your data**

```python
texts = [
    "Bhai pehla text",
    "Doosra text yaha",
    "Tisra text mast hai",
    "Chautha text bhi",
    "Paanchva example"
]
ids = [0, 1, 2, 3, 4]  # agar chaho ids bhi maintain kar sakte ho
```

---

### **2️⃣ Get embeddings**

```python
import numpy as np

# assume embeddings dim = 384
# yaha dummy embeddings le rahe hain, real me model se aayega
embeddings = [np.random.rand(384).astype('float32') for _ in texts]

# numpy array me convert
emb_array = np.array(embeddings).astype('float32')
```

---

### **3️⃣ Create Faiss index (RAM me)**

```python
import faiss

d = 384
index = faiss.IndexFlatL2(d)  # simple exact search
index.add(emb_array)
print("Index added:", index.ntotal)
```

---

### **4️⃣ Search example**

```python
query = np.random.rand(1, d).astype('float32')
D, I = index.search(query, k=3)  # top-3 nearest
print("Distances:", D)
print("Indices:", I)
print("Texts:", [texts[i] for i in I[0]])
```

---

### **5️⃣ Save index to disk (persistent)**

```python
faiss.write_index(index, "my_index.faiss")
print("Index saved to disk")
```

---

### **6️⃣ Remove from RAM**

```python
del index  # ya index = None
# RAM free ho gaya
```

---

### **7️⃣ Load back from disk whenever chahiye**

```python
index = faiss.read_index("my_index.faiss")
print("Index loaded from disk, total entries:", index.ntotal)
```

---

### **8️⃣ Optional: IDs + mapping**

* Agar IDs 0,1,2,... nahi hain, ya kisi aur order me store karna hai:

```python
id_to_text = {id_: text for id_, text in zip(ids, texts)}
# search ke baad
for i in I[0]:
    print(id_to_text[i])
```

---

✅ Ye workflow full **RAM friendly + disk persistent** hai.
Har batch ke embeddings RAM me add karo, save karo, delete kar do, phir jab chaho disk se load karo aur search karo.

