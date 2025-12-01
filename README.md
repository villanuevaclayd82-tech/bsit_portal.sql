[bsit_portal.sql](https://github.com/user-attachments/files/23848095/bsit_portal.sql)
-- =======================================
-- USERS TABLE (Main login table)
-- =======================================
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(150) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    role ENUM('student', 'faculty') NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- =======================================
-- STUDENTS TABLE
-- =======================================
CREATE TABLE students (
    student_id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    student_number VARCHAR(50) UNIQUE,
    year_level VARCHAR(20),
    course VARCHAR(50) DEFAULT 'BSIT',

    FOREIGN KEY (user_id) REFERENCES users(id)
        ON DELETE CASCADE
);

-- =======================================
-- FACULTY TABLE
-- =======================================
CREATE TABLE faculty (
    faculty_id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    position VARCHAR(100),
    department VARCHAR(100) DEFAULT 'BSIT',

    FOREIGN KEY (user_id) REFERENCES users(id)
        ON DELETE CASCADE
);

-- =======================================
-- ACTIVITY LOGS (OPTIONAL)
-- =======================================
CREATE TABLE activity_logs (
    log_id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    action VARCHAR(255),
    log_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (user_id) REFERENCES users(id)
        ON DELETE CASCADE
);
