// بيانات النظام
let products = [];
let sales = [];

// تسجيل الدخول
function login() {
    let username = document.getElementById("username").value;
    let password = document.getElementById("password").value;

    if (username === "admin" && password === "1234") {
        document.getElementById("adminPanel").classList.remove("hidden");
        document.getElementById("loginPanel").classList.add("hidden");
    } 
    else if (username === "cashier" && password === "1111") {
        document.getElementById("cashierPanel").classList.remove("hidden");
        document.getElementById("loginPanel").classList.add("hidden");
    } 
    else {
        alert("اسم المستخدم أو كلمة المرور غير صحيحة");
    }
}

// إضافة منتج
function addProduct() {
    let name = document.getElementById("pName").value;
    let price = Number(document.getElementById("pPrice").value);
    let qty = Number(document.getElementById("pQty").value);

    if (name === "" || price <= 0 || qty < 0) {
        alert("أدخلي بيانات المنتج بصورة صحيحة");
        return;
    }

    let product = {
        id: Date.now(),
        name: name,
        price: price,
        qty: qty
    };

    products.push(product);

    document.getElementById("pName").value = "";
    document.getElementById("pPrice").value = "";
    document.getElementById("pQty").value = "";

    updateSystem();

    alert("تمت إضافة المنتج بنجاح");
}

// عرض المنتجات للمدير والكاشير
function displayProducts() {
    let adminTable = document.getElementById("adminTbody");
    let cashierTable = document.getElementById("cashierTbody");

    adminTable.innerHTML = "";
    cashierTable.innerHTML = "";

    products.forEach(product => {
        adminTable.innerHTML += `
            <tr>
                <td>${product.name}</td>
                <td>${product.price} جنيه</td>
                <td>${product.qty}</td>
                <td>
                    <button onclick="deleteProduct(${product.id})">
                        حذف
                    </button>
                </td>
            </tr>
        `;

        cashierTable.innerHTML += `
            <tr>
                <td>${product.name}</td>
                <td>${product.price} جنيه</td>
                <td>${product.qty}</td>
                <td>
                    <button onclick="sellProduct(${product.id})"
                    ${product.qty <= 0 ? "disabled" : ""}>
                        بيع
                    </button>
                </td>
            </tr>
        `;
    });
}

// حذف منتج
function deleteProduct(id) {
    products = products.filter(product => product.id !== id);
    updateSystem();
}

// بيع منتج
function sellProduct(id) {
    let product = products.find(p => p.id === id);

    if (!product || product.qty <= 0) {
        alert("المنتج غير متوفر");
        return;
    }

    product.qty--;

    let sale = {
        name: product.name,
        price: product.price,
        date: new Date().toLocaleString("ar-SD")
    };

    sales.push(sale);

    showInvoice(sale);
    updateSystem();
}

// عرض الفاتورة
function showInvoice(sale) {
    document.getElementById("invoice").classList.remove("hidden");

    document.getElementById("invoiceDetails").innerHTML = `
        <p>اسم المنتج: ${sale.name}</p>
        <p>السعر: ${sale.price} جنيه</p>
        <p>التاريخ: ${sale.date}</p>
        <p>شكراً لتسوقكم معنا ❤️</p>
    `;
}

// تحديث النظام
function updateSystem() {
    displayProducts();
    updateReports();
}

// تحديث التقارير
function updateReports() {
    let totalSales = sales.reduce((sum, sale) => sum + sale.price, 0);

    document.getElementById("adminReport").innerHTML = `
        إجمالي المبيعات: ${totalSales} جنيه
        <br>
        عدد عمليات البيع: ${sales.length}
    `;

    document.getElementById("salesList").innerHTML =
        sales.map(sale => `
            <p>
                ${sale.name} - ${sale.price} جنيه
                - ${sale.date}
            </p>
        `).join("");

    let lowProducts = products.filter(product => product.qty <= 5);

    document.getElementById("adminTbody").innerHTML =
        products.map(product => `
            <tr>
                <td>${product.name}</td>
                <td>${product.price} جنيه</td>
                <td>${product.qty}</td>
                <td>
                    <button onclick="deleteProduct(${product.id})">
                        حذف
                    </button>
                </td>
            </tr>
        `).join("");

    // تحديث الإحصائيات
    let stats = document.querySelectorAll(".stat");

    if (stats.length >= 3) {
        stats[0].innerHTML = totalSales + " جنيه";
        stats[1].innerHTML = products.length;
        stats[2].innerHTML = lowProducts.length;
    }
}

// تحديث نقطة البيع
function refreshCashier() {
    displayProducts();
    updateReports();
}

// تسجيل الخروج
function logout() {
    document.getElementById("adminPanel").classList.add("hidden");
    document.getElementById("cashierPanel").classList.add("hidden");
    document.getElementById("loginPanel").classList.remove("hidden");
}

// تشغيل النظام
updateSystem();
