# Toko-Baju-Siti
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Siti Fashion Store</title>
  <style>
    body {
      font-family: 'Poppins', sans-serif;
      background: #fdfaff;
      margin: 0;
      color: #333;
    }
    header {
      background: linear-gradient(90deg, #f472b6, #ec4899);
      color: white;
      text-align: center;
      padding: 20px;
      font-size: 26px;
      font-weight: 600;
      box-shadow: 0 3px 10px rgba(0,0,0,0.1);
    }
    .container {
      max-width: 1000px;
      margin: 20px auto;
      padding: 0 16px;
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
      gap: 16px;
    }
    .card {
      background: white;
      border-radius: 12px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
      text-align: center;
      padding-bottom: 10px;
      transition: transform 0.2s;
    }
    .card:hover { transform: scale(1.03); }
    .card img {
      width: 100%;
      height: 200px;
      object-fit: cover;
      border-radius: 12px 12px 0 0;
    }
    h3 { margin: 10px 0 5px; font-size: 16px; }
    .price { color: #db2777; font-weight: bold; }
    .btn {
      background: #db2777;
      color: white;
      border: none;
      padding: 8px 12px;
      border-radius: 8px;
      cursor: pointer;
      margin-top: 6px;
    }
    .btn:hover { background: #be185d; }
    .cart {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: #db2777;
      color: white;
      padding: 12px 18px;
      border-radius: 50px;
      cursor: pointer;
      box-shadow: 0 4px 10px rgba(0,0,0,0.3);
    }
    #cartList {
      background: white;
      position: fixed;
      right: 20px;
      bottom: 80px;
      width: 300px;
      border-radius: 10px;
      box-shadow: 0 5px 20px rgba(0,0,0,0.2);
      display: none;
      padding: 15px;
      z-index: 1000;
    }
    #checkoutForm {
      display: none;
      position: fixed;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      background: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 5px 20px rgba(0,0,0,0.3);
      width: 300px;
      z-index: 2000;
    }
    input, textarea {
      width: 100%;
      padding: 6px;
      margin-bottom: 10px;
      border-radius: 6px;
      border: 1px solid #ccc;
    }
    #confirmBtn {
      background: #22c55e;
      color: white;
      border: none;
      padding: 8px;
      border-radius: 6px;
      cursor: pointer;
      width: 100%;
    }
    #cancelBtn {
      background: #ef4444;
      color: white;
      border: none;
      padding: 8px;
      border-radius: 6px;
      cursor: pointer;
      width: 100%;
      margin-top: 5px;
    }
    footer {
      background: #fce7f3;
      text-align: center;
      padding: 15px;
      font-size: 14px;
      margin-top: 40px;
      border-top: 2px solid #f9a8d4;
    }
  </style>
</head>
<body>

<header>👗 Siti Fashion</header>

<div class="container">
  <div id="productGrid" class="grid"></div>
</div>

<!-- Tambahan bagian alamat toko -->
<footer>
  <strong>Alamat Toko:</strong><br>
  Jl. Mawar No. 12, Kel. Sukamaju, Kec. Bandung Wetan, Kota Bandung<br>
  📞 WA: 0812-3456-7890 | 🕒 Buka: 08.00 - 20.00 WIB
</footer>

<div id="cartList"></div>
<div id="cartBtn" class="cart">🛍️ <span id="cartCount">0</span></div>

<div id="checkoutForm">
  <h3>Checkout</h3>
  <label>Nama:</label>
  <input type="text" id="nama" placeholder="Masukkan nama kamu">
  <label>No HP:</label>
  <input type="text" id="hp" placeholder="Masukkan nomor HP">
  <label>Alamat:</label>
  <textarea id="alamat" rows="3" placeholder="Masukkan alamat lengkap"></textarea>
  <button id="confirmBtn" onclick="confirmCheckout()">Konfirmasi Pembelian</button>
  <button id="cancelBtn" onclick="closeCheckout()">Batal</button>
</div>

<script>
  const products = [
    {id:1,name:"Gamis Polos Lavender",price:180000,img:"https://images.unsplash.com/photo-1618354691373-d851c9763f29?w=500"},
    {id:2,name:"Dress Muslim Cream",price:200000,img:"https://images.unsplash.com/photo-1602810318383-eab76e0b9a1a?w=500"},
    {id:3,name:"Blouse Putih Simple",price:130000,img:"https://images.unsplash.com/photo-1582233479363-847d1f6f3d00?w=500"},
    {id:4,name:"Tunik Casual Hitam",price:150000,img:"https://images.unsplash.com/photo-1582233479363-847d1f6f3d00?w=500"},
    {id:5,name:"Cardigan Rajut Pink",price:170000,img:"https://images.unsplash.com/photo-1618354691373-d851c9763f29?w=500"}
  ];

  let cart = [];
  const grid = document.getElementById("productGrid");
  const cartBtn = document.getElementById("cartBtn");
  const cartList = document.getElementById("cartList");
  const cartCount = document.getElementById("cartCount");
  const checkoutForm = document.getElementById("checkoutForm");

  products.forEach(p => {
    const card = document.createElement("div");
    card.className = "card";
    card.innerHTML = `
      <img src="${p.img}" alt="${p.name}">
      <h3>${p.name}</h3>
      <div class="price">Rp ${p.price.toLocaleString()}</div>
      <button class="btn" onclick="addToCart(${p.id})">Tambah ke Keranjang</button>
    `;
    grid.appendChild(card);
  });

  function addToCart(id){
    const item = products.find(p => p.id === id);
    cart.push(item);
    cartCount.textContent = cart.length;
  }

  cartBtn.addEventListener("click", ()=>{
    cartList.style.display = cartList.style.display === "block" ? "none" : "block";
    showCart();
  });

  function showCart(){
    if(cart.length === 0){
      cartList.innerHTML = "<p>Keranjang kosong</p>";
      return;
    }
    let html = "<h3>Keranjang Belanja</h3>";
    let total = 0;
    cart.forEach(item=>{
      html += `<div>${item.name} - Rp ${item.price.toLocaleString()}</div>`;
      total += item.price;
    });
    html += `<hr><strong>Total: Rp ${total.toLocaleString()}</strong><br><br>
             <button class='btn' onclick='openCheckout(${total})'>Checkout</button>`;
    cartList.innerHTML = html;
  }

  function openCheckout(total){
    checkoutForm.style.display = "block";
    checkoutForm.dataset.total = total;
  }

  function closeCheckout(){
    checkoutForm.style.display = "none";
  }

  function confirmCheckout(){
    const nama = document.getElementById("nama").value.trim();
    const hp = document.getElementById("hp").value.trim();
    const alamat = document.getElementById("alamat").value.trim();
    const total = checkoutForm.dataset.total;

    if(!nama || !hp || !alamat){
      alert("Harap isi semua data checkout terlebih dahulu!");
      return;
    }

    alert(`✅ Terima kasih ${nama}!\nPesanan kamu sudah diterima.\nTotal: Rp ${parseInt(total).toLocaleString()}\nNo HP: ${hp}\nAlamat: ${alamat}\n\nBarang akan segera dikirim 💖`);

    cart = [];
    cartCount.textContent = 0;
    cartList.style.display = "none";
    checkoutForm.style.display = "none";
  }
</script>

</body>
</html>
