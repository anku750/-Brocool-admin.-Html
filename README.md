<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Brocool Admin Panel</title>
  <script src="https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.12.0/firebase-database.js"></script>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #00b09b, #96c93d);
      color: #fff;
      text-align: center;
      padding: 40px;
    }
    input, button {
      margin: 5px;
      padding: 10px;
      border-radius: 10px;
      border: none;
      font-size: 14px;
    }
    .product {
      background: rgba(255,255,255,0.15);
      border-radius: 10px;
      padding: 15px;
      margin: 10px auto;
      width: 300px;
    }
    img {
      width: 100%;
      border-radius: 10px;
    }
  </style>
</head>
<body>
  <h1>🧊 Brocool Admin Panel</h1>
  <input type="text" id="productName" placeholder="Product Name">
  <input type="text" id="productPrice" placeholder="Price (₹)">
  <input type="file" id="productImage" accept="image/*">
  <button onclick="addProduct()">Add Product</button>

  <h2>All Products</h2>
  <div id="productList"></div>

  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
    import { getDatabase, ref, push, onValue, remove } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-database.js";

    const firebaseConfig = {
      apiKey: "YOUR_API_KEY",
      authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
      databaseURL: "https://YOUR_PROJECT_ID.firebaseio.com",
      projectId: "YOUR_PROJECT_ID",
      storageBucket: "YOUR_PROJECT_ID.appspot.com",
      messagingSenderId: "YOUR_SENDER_ID",
      appId: "YOUR_APP_ID"
    };

    const app = initializeApp(firebaseConfig);
    const db = getDatabase(app);
    const productList = document.getElementById("productList");

    function addProduct() {
      const name = document.getElementById("productName").value;
      const price = document.getElementById("productPrice").value;
      const file = document.getElementById("productImage").files[0];

      if (!name || !price || !file) return alert("Please fill all fields!");

      const reader = new FileReader();
      reader.onload = function(e) {
        const image = e.target.result;
        const productRef = ref(db, "products");
        push(productRef, { name, price, image });
      };
      reader.readAsDataURL(file);
    }

    function renderProducts() {
      const productRef = ref(db, "products");
      onValue(productRef, (snapshot) => {
        const data = snapshot.val();
        productList.innerHTML = "";
        for (let id in data) {
          const p = data[id];
          productList.innerHTML += `
            <div class="product">
              <img src="${p.image}" alt="${p.name}">
              <h3>${p.name}</h3>
              <p>₹${p.price}</p>
              <button onclick="deleteProduct('${id}')">Delete</button>
            </div>`;
        }
      });
    }

    window.deleteProduct = function(id) {
      remove(ref(db, "products/" + id));
    }

    renderProducts();
  </script>
</body>
</html>
