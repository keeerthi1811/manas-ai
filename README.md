## ⚙️ Setup Instructions

### 1️⃣ Clone Repository

```bash
git clone <your-repo-link>
cd manas-ai
```

---

### 2️⃣ Create Virtual Environment

```bash
python -m venv venv
```

---

### 3️⃣ Activate Virtual Environment

#### Windows:

```bash
venv\Scripts\activate
```

#### Mac/Linux:

```bash
source venv/bin/activate
```

---

### 4️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 5️⃣ Create `.env` File

Create a `.env` file in the root directory:

```
AWS_ACCESS_KEY=your_access_key
AWS_SECRET_KEY=your_secret_key
AWS_REGION=ap-south-1
S3_BUCKET=your_bucket_name
```

---

### 6️⃣ AWS Setup (Required)

Make sure you have:

* S3 bucket created
* IAM user with:

  * AmazonS3FullAccess
  * AmazonTranscribeFullAccess
  * AmazonPollyFullAccess
  * AmazonBedrockFullAccess

---

### 7️⃣ Run the App

```bash
streamlit run app/ui/app.py
```
