# ERM Case Studies

## Case Study 1: University Enrollment

### 1. Entities
- Student
- Course
- Professor

### 2. Attributes
**Student**
- student_id
- name
- major

**Course**
- course_id
- name
- credits

**Professor**
- professor_id
- name
- department

### 3. Primary Keys and Foreign Keys
**Primary Keys**
- Student: student_id
- Course: course_id
- Professor: professor_id

**Foreign Keys**
- In a full database design, an enrollment table would use student_id and course_id as foreign keys.
- The course table could use professor_id as a foreign key to show which professor teaches the course.

### 4. Cardinality
- Student to Course: Many-to-Many
- Professor to Course: One-to-Many

### 5. ERM Diagram
See the University ERM diagram file.


## Case Study 2: Hospital Management System

### 1. Entities
- Patient
- Doctor
- Appointment

### 2. Attributes
**Patient**
- patient_id
- name
- date_of_birth
- medical_history

**Doctor**
- doctor_id
- name
- specialty
- phone

**Appointment**
- appointment_id
- date
- time

### 3. Primary Keys and Foreign Keys
**Primary Keys**
- Patient: patient_id
- Doctor: doctor_id
- Appointment: appointment_id

**Foreign Keys**
- Appointment would use patient_id as a foreign key.
- Appointment would use doctor_id as a foreign key.

### 4. Relationships
- Patient to Appointment: One-to-Many
- Doctor to Appointment: One-to-Many

### 5. ERM Diagram
See the Hospital ERM diagram file.


## Case Study 3: Library System

### 1. Entities
- Member
- Book

### 2. Attributes
**Member**
- member_id
- name
- address
- phone

**Book**
- book_id
- title
- author
- genre

**Borrow Relationship**
- borrow_date
- return_date

### 3. Primary Keys and Foreign Keys
**Primary Keys**
- Member: member_id
- Book: book_id

**Foreign Keys**
- In a full database design, a borrow table would use member_id and book_id as foreign keys.

### 4. Cardinality
- Member to Book: Many-to-Many

### 5. ERM Diagram
See the Library ERM diagram file.