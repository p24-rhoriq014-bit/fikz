const express = require('express');
const mysql = require('mysql2');
const cors = require('cors');
const jwt = require('jsonwebtoken');
const app = express();

app.use(cors());
app.use(express.json());

const SECRET_KEY = "rofik_secret_key_123"; // bebas tapi jangan dibocorkan

axios.get("http://localhost:3000/data", {
  headers: {
    Authorization: "Bearer " + localStorage.getItem("token")
  }
});

localStorage.setItem("token", response.data.token);


const db = mysql.createConnection({
  host: 'localhost',
  user: 'root',
  password: '',
  database: 'databases_api'
});

db.connect((err) => {
  if (err) console.log('❌ Koneksi gagal:', err);
  else console.log('✅ Terhubung ke MySQL');
});


// ======================================================
// 🔐 MIDDLEWARE CEK TOKEN
// ======================================================
function verifyToken(req, res, next) {
  const token = req.headers.authorization?.split(" ")[1];

  if (!token) {
    return res.status(403).json({ message: "Token tidak ada" });
  }

  jwt.verify(token, SECRET_KEY, (err, decoded) => {
    if (err) return res.status(401).json({ message: "Token tidak valid" });
    req.user = decoded; // Simpan data user
    next();
  });
}


// ======================================================
// 🔑 LOGIN - GENERATE JWT
// ======================================================
app.post('/login', (req, res) => {
  const { username, password } = req.body;
  const sql = 'SELECT * FROM users WHERE username = ? AND password = ?';

  db.query(sql, [username, password], (err, result) => {
    if (err) {
      return res.status(500).json({ message: 'Server error', error: err });
    }

    if (result.length > 0) {

      // Generate token
      const token = jwt.sign(
        { id: result[0].id, username: result[0].username },
        SECRET_KEY,
        { expiresIn: '1h' } // token berlaku 1 jam
      );

      return res.json({
        success: true,
        message: "Login berhasil",
        token: token,
        user: result[0]
      });
    } else {
      return res.json({ success: false, message: 'Username atau password salah' });
    }
  });
});


// ======================================================
// 📌 GET data (PROTECTED - butuh token)
// ======================================================
app.get('/data', verifyToken, (req, res) => {
  const sql = 'SELECT * FROM produk';
  db.query(sql, (err, result) => {
    if (err) return res.status(500).json({ message: 'Gagal ambil data', error: err });
    res.json(result);
  });
});

// ======================================================
// ➕ Tambah produk (PROTECTED)
// ======================================================
app.post('/tambah', verifyToken, (req, res) => {
  const { nama, harga, stok } = req.body;
  const sql = 'INSERT INTO produk (nama, harga, stok) VALUES (?, ?, ?)';
  db.query(sql, [nama, harga, stok], (err) => {
    if (err) return res.status(500).json({ message: 'Gagal tambah data', error: err });
    res.json({ success: true, message: 'Data berhasil ditambah' });
  });
});

// ======================================================
// ✏ Edit produk (PROTECTED)
// ======================================================
app.put('/edit/:id', verifyToken, (req, res) => {
  const { id } = req.params;
  const { nama, harga, stok } = req.body;
  const sql = 'UPDATE produk SET nama=?, harga=?, stok=? WHERE id=?';
  db.query(sql, [nama, harga, stok, id], (err) => {
    if (err) return res.status(500).json({ message: 'Gagal update', error: err });
    res.json({ success: true, message: 'Data berhasil diubah' });
  });
});

// ======================================================
// ❌ DELETE produk (PROTECTED)
// ======================================================
app.delete('/hapus/:id', verifyToken, (req, res) => {
  const { id } = req.params;
  const sql = 'DELETE FROM produk WHERE id=?';
  db.query(sql, [id], (err) => {
    if (err) return res.status(500).json({ message: 'Gagal hapus data', error: err });
    res.json({ success: true, message: 'Data berhasil dihapus' });
  });
});


app.listen(3000, () => console.log('🚀 Server berjalan di http://localhost:3000'));
