CREATE DATABASE IF NOT EXISTS db_sekolah;
USE db_sekolah;

CREATE TABLE IF NOT EXISTS siswa (
    id INT(11) NOT NULL AUTO_INCREMENT PRIMARY KEY,
    nis VARCHAR(20) NOT NULL UNIQUE,
    nama VARCHAR(100) NOT NULL,
    kelas VARCHAR(20) NOT NULL,
    alamat TEXT NOT NULL
);

INSERT INTO siswa (nis, nama, kelas, alamat) VALUES
('2401001', 'Andi Pratama', 'XI RPL 1', 'Jl. Merdeka No. 10, Bandung'),
('2401002', 'Siti Aisyah', 'XI RPL 1', 'Jl. Cihampelas No. 25, Bandung'),
('2401003', 'Budi Santoso', 'XI RPL 2', 'Jl. Dago No. 7, Bandung');
