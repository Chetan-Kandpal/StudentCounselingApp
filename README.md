# Students Counseling Web Application

A full-stack web application built during summer vacations for managing student registration, academic profile and marks submission, merit-based branch counseling, bank payment receipt verification, and offer letter generation.

---

## Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript (Responsive across mobile, tablet, and desktop)
- **Backend:** Node.js (Express.js)
- **Database:** MongoDB (Mongoose)
- **Authentication & Verification:** Email/Password, Gmail / Phone / OTP / Captcha / OAuth (as configured in your auth routes)

---

## Key Features

### 1. Student Authentication
- Dedicated **Sign Up** and **Sign In** pages for students.
- Supports credential-based login along with additional verification/login options (such as Gmail, phone, OTP, Captcha, or OAuth).

### 2. Student Profile & Academic Marks Submission
- Accessible after student login.
- Captures **personal information** along with subject-wise marks for:
  - **High School:** Math, Science, English, Hindi, and other required subjects.
  - **10+2:** Physics, Chemistry, Mathematics, and other required subjects.
- Persists student profiles, subject marks, calculated totals, and branch preferences in **MongoDB**.

### 3. Admin Authentication & Counseling Panel
- Separate **Admin Sign Up** and **Admin Sign In** pages/workflows.
- Displays students ranked in **descending order** based on their **10+2 total marks**.
- Allows admins to review each student's **two opted branch choices** and **manually allocate seats**.

### 4. Seat Acceptance, Fee Payment Receipt & Offer Letter
- Allocated seat details appear on the **Student Dashboard** after login.
- Students can **accept** the allocated branch, which unlocks the **Payment / Receipt Submission** view.
- Students submit their **bank deposit receipt** details/proof for the requisite fee.
- Admins **verify** the submitted receipt, after which an **Offer Letter** specifying the allocated branch is generated for the student.

### 5. Responsive & Consistent UI
- Styled with a consistent color palette, typography, and layout components.
- Adapts cleanly to mobile, tablet, and desktop screen sizes.

---


```text

Prerequisites
Node.js (v18+ recommended)

npm

MongoDB (local MongoDB instance or MongoDB Atlas cluster)

Installation & Setup
Clone the repository

Bash
git clone <your-repository-url>
cd <your-project-folder>
Install dependencies

Bash
npm install
Configure environment variables
Create a .env file in the root directory and add your configuration values:

Code snippet
PORT=3000
MONGODB_URI=mongodb://127.0.0.1:27017/students_counseling
SESSION_SECRET=your_secret_key_here
(Add any additional API keys or secrets used for OTP, Captcha, email, or OAuth.)

Start the server

Bash
npm start
(Or run npm run dev if you use nodemon during development.)

Open in browser
Visit http://localhost:3000 (or the port configured in .env).

End-to-End Counseling Workflow
Register & Sign In: A student creates an account and logs in.

Submit Details & Marks: The student fills out personal details, High School marks, 10+2 marks, and two preferred branches.

Rank & Allot Seats: An admin signs in to the Admin Panel, views students sorted by 10+2 total marks (highest first), and manually assigns a branch based on the student's choices.

Accept Seat & Upload Receipt: The student sees the allotted branch, accepts it, and submits the bank fee deposit receipt.

Verify & Generate Offer Letter: The admin verifies the payment receipt, enabling the student's offer letter with the confirmed branch.
