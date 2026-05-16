# Student-Management-API
```
A simple  student management built with python and flask
```
# Features
```
1. Student add 
2. cheak students 
3. cheak student from ID 
4. Student delete 
5. SQLite Database mein automatically  

```
# Files
```
student management.py — Main Code
requirements.txt — Libraries
students.db — Database 
```
# How To Run
```
Step 1 — Libraries Install karo
bash pip install -r requirements.txt
Step 2 — Run 
python student management.py
Terminal :
Running on http://127.0.0.1:5000

```

#  API Endpoints
 ```
| Method | Endpoint | Kaam |
|--------|----------|------|
| GET | `/` | API check |
| POST | `/add_student` | Student add |
| GET | `/students` | cheak all students |
| GET | `/student/1` |  cheak ID 1 student  |
| DELETE | `/delete_student/1` | ID 1 student

```
# Student Add karne ka Tarika
 
## Thunder Client :
 
- **Method:** POST
- **URL:** `http://127.0.0.1:5000/add_student`
- **Body:** JSON
```json
{
  "id": 1,
  "name": "Maheen Asad",
  "age": 20,
  "grade": "A",
  "subject": "Computer Science"
}
```
 
## Output
 
```json
{
  "message": "Student added successfully"
}
```
 
# Saare Students ka Output Example
 
```json
[
  {
    "id": 1,
    "name": "Maheen Asad",
    "age": 20,
    "grade": "B",
    "subject": "Computer Science"
  },
  {
    "id": 2,
    "name": "Sara Khan",
    "age": 21,
    "grade": "A",
    "subject": "Mathematics"
  }
]
```
 # what can i learn from this program
  ```
- **Flask** — Python se REST API banai
- **SQLite** — Database  use kiya
- **SQL** — INSERT, SELECT, DELETE queries
- **REST API** — GET, POST, DELETE methods
- **JSON** — Data send aur receive karna
- **Error Handling** — Errors 
```
user name: MAHEEN ASAD
---




