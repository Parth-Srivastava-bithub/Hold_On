### **1️⃣ Text/Input**

* Tumhare paas raw text hota hai.
  Example: `"Parth loves coding"`

---

### **2️⃣ Tokenization**

* Text ko **tokens** me todte hain.
* MiniLM ka tokenizer check karta hai kaunse words/subwords ka **ID** dictionary me hai.
* Example: `"Parth loves coding"` → `["Parth", "love", "##s", "coding"]` → `[101, 2003, 4567, 7890]`

---

### **3️⃣ Convert Tokens to Embeddings**

* MiniLM model har token ID ko **vector** me map karta hai.
* Vector size fixed (MiniLM base = 384 dims)
* Example:

  ```
  "Parth" → [0.12, -0.33, ..., 0.44] (384-dim)
  "love" → [0.05, -0.10, ..., 0.20]
  ...
  ```

---

### **4️⃣ Pooling**

* Sentence ke liye **single vector** chahiye → pooling karte hain

  * Common: `mean pooling` (sab token vectors ka average)
* Example: 4 token vectors → **1 sentence embedding** (384 dims)

---

### **5️⃣ Store / Index**

* Ye embedding store karte hain FAISS/other vector DB me
* FAISS use karke **similarity search** kar sakte ho
* Har input ka unique ID (jaise `text_001`) database me store hota hai → jab search karenge result ke saath text link ho sake

---

### **6️⃣ Query/Search**

* User query → same MiniLM se embedding
* FAISS me search → nearest embeddings find
* Result → top-k similar texts return

---

### **7️⃣ Optional: Advanced Steps**

* **Metadata attach** → author, date, topic
* **Multiple embeddings** → paragraph-level, document-level
* **Refinement** → fine-tune MiniLM for domain-specific data

---

💡 **Bottom line:**

* Tokens → token vectors → pooling → 1 vector per input → store/search with FAISS.
* Chahe sentence lamba ho ya chhota, **final embedding size hamesha 384** (MiniLM base)

---

