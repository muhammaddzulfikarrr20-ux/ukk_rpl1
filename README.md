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


koneksi.php
<?php
$host = "localhost";
$user = "root";
$pass = "";
$db   = "db_sekolah";

$conn = mysqli_connect($host, $user, $pass, $db);

if (!$conn) {
    die("Koneksi database gagal: " . mysqli_connect_error());
}

mysqli_set_charset($conn, "utf8mb4");


index.php
<?php
include "koneksi.php";

$keyword = isset($_GET['cari']) ? trim($_GET['cari']) : "";

if ($keyword !== "") {
    $like = "%" . $keyword . "%";
    $stmt = mysqli_prepare($conn, "SELECT id, nis, nama, kelas, alamat FROM siswa WHERE nis LIKE ? OR nama LIKE ? OR kelas LIKE ? ORDER BY id DESC");
    mysqli_stmt_bind_param($stmt, "sss", $like, $like, $like);
    mysqli_stmt_execute($stmt);
    $result = mysqli_stmt_get_result($stmt);
} else {
    $result = mysqli_query($conn, "SELECT id, nis, nama, kelas, alamat FROM siswa ORDER BY id DESC");
}
?>
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Data Siswa</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>Data Siswa</h1>
            <a href="tambah.php" class="btn btn-primary">+ Tambah Siswa</a>
        </div>

        <form method="GET" action="index.php" class="search-form">
            <input type="text" name="cari" placeholder="Cari NIS, nama, atau kelas..." value="<?= htmlspecialchars($keyword) ?>">
            <button type="submit" class="btn btn-secondary">Cari</button>
            <?php if ($keyword !== ""): ?>
                <a href="index.php" class="btn btn-reset">Reset</a>
            <?php endif; ?>
        </form>

        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>No</th>
                        <th>NIS</th>
                        <th>Nama</th>
                        <th>Kelas</th>
                        <th>Alamat</th>
                        <th>Aksi</th>
                    </tr>
                </thead>
                <tbody>
                    <?php if ($result && mysqli_num_rows($result) > 0): ?>
                        <?php $no = 1; ?>
                        <?php while ($row = mysqli_fetch_assoc($result)): ?>
                            <tr>
                                <td><?= $no++ ?></td>
                                <td><?= htmlspecialchars($row['nis']) ?></td>
                                <td><?= htmlspecialchars($row['nama']) ?></td>
                                <td><?= htmlspecialchars($row['kelas']) ?></td>
                                <td><?= htmlspecialchars($row['alamat']) ?></td>
                                <td class="aksi">
                                    <a href="edit.php?id=<?= (int)$row['id'] ?>" class="btn btn-edit">Edit</a>
                                    <a href="hapus.php?id=<?= (int)$row['id'] ?>" class="btn btn-hapus" onclick="return confirm('Yakin ingin menghapus data ini?')">Hapus</a>
                                </td>
                            </tr>
                        <?php endwhile; ?>
                    <?php else: ?>
                        <tr>
                            <td colspan="6" class="empty">Data siswa belum ada atau tidak ditemukan.</td>
                        </tr>
                    <?php endif; ?>
                </tbody>
            </table>
        </div>
    </div>
</body>
</html>


tambah.php
<?php
include "koneksi.php";

$error = "";
$nis = "";
$nama = "";
$kelas = "";
$alamat = "";

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $nis    = trim($_POST['nis'] ?? "");
    $nama   = trim($_POST['nama'] ?? "");
    $kelas  = trim($_POST['kelas'] ?? "");
    $alamat = trim($_POST['alamat'] ?? "");

    if ($nis === "" || $nama === "" || $kelas === "" || $alamat === "") {
        $error = "Semua field wajib diisi.";
    } else {
        $cek = mysqli_prepare($conn, "SELECT id FROM siswa WHERE nis = ?");
        mysqli_stmt_bind_param($cek, "s", $nis);
        mysqli_stmt_execute($cek);
        mysqli_stmt_store_result($cek);

        if (mysqli_stmt_num_rows($cek) > 0) {
            $error = "NIS sudah terdaftar, gunakan NIS lain.";
        } else {
            $stmt = mysqli_prepare($conn, "INSERT INTO siswa (nis, nama, kelas, alamat) VALUES (?, ?, ?, ?)");
            mysqli_stmt_bind_param($stmt, "ssss", $nis, $nama, $kelas, $alamat);

            if (mysqli_stmt_execute($stmt)) {
                header("Location: index.php");
                exit;
            } else {
                $error = "Gagal menyimpan data siswa.";
            }
            mysqli_stmt_close($stmt);
        }
        mysqli_stmt_close($cek);
    }
}
?>
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tambah Siswa</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container form-container">
        <h1>Tambah Data Siswa</h1>

        <?php if ($error !== ""): ?>
            <div class="alert"><?= htmlspecialchars($error) ?></div>
        <?php endif; ?>

        <form method="POST" action="tambah.php" class="form-box">
            <label for="nis">NIS</label>
            <input type="text" id="nis" name="nis" value="<?= htmlspecialchars($nis) ?>" required>

            <label for="nama">Nama Lengkap</label>
            <input type="text" id="nama" name="nama" value="<?= htmlspecialchars($nama) ?>" required>

            <label for="kelas">Kelas</label>
            <input type="text" id="kelas" name="kelas" value="<?= htmlspecialchars($kelas) ?>" placeholder="Contoh: XI RPL 1" required>

            <label for="alamat">Alamat</label>
            <textarea id="alamat" name="alamat" rows="4" required><?= htmlspecialchars($alamat) ?></textarea>

            <div class="form-actions">
                <button type="submit" class="btn btn-primary">Simpan</button>
                <a href="index.php" class="btn btn-secondary">Kembali</a>
            </div>
        </form>
    </div>
</body>
</html>


edit.php
<?php
include "koneksi.php";

$id = isset($_GET['id']) ? (int)$_GET['id'] : 0;
if ($id <= 0) {
    header("Location: index.php");
    exit;
}

$stmt = mysqli_prepare($conn, "SELECT id, nis, nama, kelas, alamat FROM siswa WHERE id = ?");
mysqli_stmt_bind_param($stmt, "i", $id);
mysqli_stmt_execute($stmt);
$result = mysqli_stmt_get_result($stmt);
$siswa = mysqli_fetch_assoc($result);
mysqli_stmt_close($stmt);

if (!$siswa) {
    header("Location: index.php");
    exit;
}

$error = "";
$nis    = $siswa['nis'];
$nama   = $siswa['nama'];
$kelas  = $siswa['kelas'];
$alamat = $siswa['alamat'];

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $nis    = trim($_POST['nis'] ?? "");
    $nama   = trim($_POST['nama'] ?? "");
    $kelas  = trim($_POST['kelas'] ?? "");
    $alamat = trim($_POST['alamat'] ?? "");

    if ($nis === "" || $nama === "" || $kelas === "" || $alamat === "") {
        $error = "Semua field wajib diisi.";
    } else {
        $cek = mysqli_prepare($conn, "SELECT id FROM siswa WHERE nis = ? AND id != ?");
        mysqli_stmt_bind_param($cek, "si", $nis, $id);
        mysqli_stmt_execute($cek);
        mysqli_stmt_store_result($cek);

        if (mysqli_stmt_num_rows($cek) > 0) {
            $error = "NIS sudah dipakai siswa lain.";
        } else {
            $upd = mysqli_prepare($conn, "UPDATE siswa SET nis = ?, nama = ?, kelas = ?, alamat = ? WHERE id = ?");
            mysqli_stmt_bind_param($upd, "ssssi", $nis, $nama, $kelas, $alamat, $id);

            if (mysqli_stmt_execute($upd)) {
                header("Location: index.php");
                exit;
            } else {
                $error = "Gagal memperbarui data siswa.";
            }
            mysqli_stmt_close($upd);
        }
        mysqli_stmt_close($cek);
    }
}
?>
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Edit Siswa</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container form-container">
        <h1>Edit Data Siswa</h1>

        <?php if ($error !== ""): ?>
            <div class="alert"><?= htmlspecialchars($error) ?></div>
        <?php endif; ?>

        <form method="POST" action="edit.php?id=<?= $id ?>" class="form-box">
            <label for="nis">NIS</label>
            <input type="text" id="nis" name="nis" value="<?= htmlspecialchars($nis) ?>" required>

            <label for="nama">Nama Lengkap</label>
            <input type="text" id="nama" name="nama" value="<?= htmlspecialchars($nama) ?>" required>

            <label for="kelas">Kelas</label>
            <input type="text" id="kelas" name="kelas" value="<?= htmlspecialchars($kelas) ?>" required>

            <label for="alamat">Alamat</label>
            <textarea id="alamat" name="alamat" rows="4" required><?= htmlspecialchars($alamat) ?></textarea>

            <div class="form-actions">
                <button type="submit" class="btn btn-primary">Update</button>
                <a href="index.php" class="btn btn-secondary">Kembali</a>
            </div>
        </form>
    </div>
</body>
</html>


hapus.php
<?php
include "koneksi.php";

$id = isset($_GET['id']) ? (int)$_GET['id'] : 0;

if ($id > 0) {
    $stmt = mysqli_prepare($conn, "DELETE FROM siswa WHERE id = ?");
    mysqli_stmt_bind_param($stmt, "i", $id);
    mysqli_stmt_execute($stmt);
    mysqli_stmt_close($stmt);
}

header("Location: index.php");
exit;



style.css
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    font-family: Arial, Helvetica, sans-serif;
}

body {
    background-color: #f4f6f9;
    color: #1f2937;
    padding: 24px;
}

.container {
    max-width: 960px;
    margin: 0 auto;
    background: #ffffff;
    padding: 24px;
    border-radius: 10px;
    box-shadow: 0 4px 14px rgba(0, 0, 0, 0.06);
}

.form-container {
    max-width: 560px;
}

.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 12px;
    margin-bottom: 20px;
}

h1 {
    font-size: 22px;
}

.search-form {
    display: flex;
    gap: 8px;
    margin-bottom: 18px;
}

.search-form input {
    flex: 1;
    padding: 10px 12px;
    border: 1px solid #cbd5e1;
    border-radius: 6px;
}

.table-wrap {
    overflow-x: auto;
}

table {
    width: 100%;
    border-collapse: collapse;
}

th, td {
    padding: 12px;
    border-bottom: 1px solid #e2e8f0;
    text-align: left;
}

th {
    background-color: #f8fafc;
    font-weight: bold;
}

.empty {
    text-align: center;
    color: #64748b;
    padding: 20px;
}

.aksi {
    white-space: nowrap;
}

.btn {
    display: inline-block;
    padding: 8px 14px;
    border: none;
    border-radius: 6px;
    text-decoration: none;
    font-size: 14px;
    cursor: pointer;
}

.btn-primary {
    background-color: #2563eb;
    color: #ffffff;
}

.btn-secondary {
    background-color: #475569;
    color: #ffffff;
}

.btn-reset {
    background-color: #e2e8f0;
    color: #1e293b;
}

.btn-edit {
    background-color: #d97706;
    color: #ffffff;
    padding: 6px 10px;
    font-size: 13px;
}

.btn-hapus {
    background-color: #dc2626;
    color: #ffffff;
    padding: 6px 10px;
    font-size: 13px;
}

.form-box {
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.form-box label {
    font-weight: bold;
    font-size: 14px;
    margin-top: 4px;
}

.form-box input,
.form-box textarea {
    padding: 10px 12px;
    border: 1px solid #cbd5e1;
    border-radius: 6px;
    font-size: 14px;
}

.form-actions {
    display: flex;
    gap: 10px;
    margin-top: 12px;
}

.alert {
    background-color: #fee2e2;
    color: #991b1b;
    border: 1px solid #fca5a5;
    padding: 10px 12px;
    border-radius: 6px;
    margin-bottom: 14px;
    font-size: 14px;
}
