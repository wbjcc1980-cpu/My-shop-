# My-shop-
My favorite part 
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>梦想生活馆 - 品质生活从这里开始</title>
    
    <!-- 字体图标 -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #ff6b6b;
            --secondary: #4ecdc4;
            --dark: #2c3e50;
            --light: #ecf0f1;
            --warning: #f39c12;
            --success: #27ae60;
        }

        body {
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            color: var(--dark);
            overflow-x: hidden;
        }

        /* 导航栏 */
        .navbar {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            z-index: 1000;
            padding: 1rem 0;
            box-shadow: 0 2px 20px rgba(0,0,0,0.1);
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 2rem;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            color: var(--primary);
        }

        .nav-menu {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-link {
            text-decoration: none;
            color: var(--dark);
            font-weight: 500;
            transition: color 0.3s ease;
            cursor: pointer;
        }

        .nav-link:hover {
            color: var(--primary);
        }

        .cart-icon {
            position: relative;
            cursor: pointer;
            font-size: 1.5rem;
        }

        .cart-count {
            position: absolute;
            top: -8px;
            right: -8px;
            background: var(--primary);
            color: white;
            border-radius: 50%;
            width: 20px;
            height: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.8rem;
        }

        /* 主要内容区域 */
        .main-content {
            margin-top: 80px;
        }

        .section {
            min-height: 100vh;
            padding: 4rem 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            color: var(--dark);
        }

        /* 首页横幅 */
        .hero {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            text-align: center;
            padding: 6rem 2rem;
            border-radius: 20px;
            margin-bottom: 4rem;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
        }

        .cta-button {
            background: white;
            color: var(--primary);
            padding: 1rem 2rem;
            border: none;
            border-radius: 50px;
            font-size: 1.1rem;
            font-weight: bold;
            cursor: pointer;
            transition: transform 0.3s ease;
        }

        .cta-button:hover {
            transform: translateY(-2px);
        }

        /* 产品网格 */
        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .product-card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transition: transform 0.3s ease;
        }

        .product-card:hover {
            transform: translateY(-10px);
        }

        .product-image {
            width: 100%;
            height: 200px;
            background: linear-gradient(45deg, #f093fb 0%, #f5576c 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3rem;
            color: white;
        }

        .product-info {
            padding: 1.5rem;
        }

        .product-title {
            font-size: 1.3rem;
            margin-bottom: 0.5rem;
            color: var(--dark);
        }

        .product-price {
            font-size: 1.5rem;
            color: var(--primary);
            font-weight: bold;
            margin-bottom: 1rem;
        }

        .product-description {
            color: #666;
            margin-bottom: 1.5rem;
        }

        .add-to-cart {
            background: var(--primary);
            color: white;
            border: none;
            padding: 0.8rem 1.5rem;
            border-radius: 25px;
            cursor: pointer;
            width: 100%;
            font-size: 1rem;
            transition: background 0.3s ease;
        }

        .add-to-cart:hover {
            background: #e55a5a;
        }

        /* 生活界面 */
        .life-gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .life-card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        .life-image {
            width: 100%;
            height: 250px;
            background: linear-gradient(45deg, #667eea 0%, #764ba2 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.5rem;
            color: white;
        }

        .life-content {
            padding: 1.5rem;
        }

        /* 知识更新 */
        .knowledge-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
        }

        .knowledge-card {
            background: white;
            border-radius: 15px;
            padding: 2rem;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        .knowledge-date {
            color: var(--primary);
            font-weight: bold;
            margin-bottom: 1rem;
        }

        .knowledge-title {
            font-size: 1.3rem;
            margin-bottom: 1rem;
            color: var(--dark);
        }

        /* 联系我们 */
        .contact-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            align-items: start;
        }

        .contact-form {
            background: white;
            padding: 2rem;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: bold;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 0.8rem;
            border: 2px solid #e0e0e0;
            border-radius: 8px;
            font-size: 1rem;
            transition: border-color 0.3s ease;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--primary);
        }

        .submit-btn {
            background: var(--primary);
            color: white;
            border: none;
            padding: 1rem 2rem;
            border-radius: 25px;
            cursor: pointer;
            font-size: 1.1rem;
            width: 100%;
            transition: background 0.3s ease;
        }

        .submit-btn:hover {
            background: #e55a5a;
        }

        .contact-info {
            background: white;
            padding: 2rem;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        .info-item {
            display: flex;
            align-items: center;
            margin-bottom: 1.5rem;
        }

        .info-item i {
            font-size: 1.5rem;
            color: var(--primary);
            margin-right: 1rem;
        }

        /* 购物车模态框 */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.8);
            z-index: 2000;
            overflow-y: auto;
        }

        .modal-content {
            background: white;
            margin: 2rem auto;
            padding: 2rem;
            border-radius: 15px;
            max-width: 800px;
            position: relative;
        }

        .close-modal {
            position: absolute;
            top: 1rem;
            right: 1rem;
            font-size: 2rem;
            cursor: pointer;
            color: #999;
        }

        .cart-items {
            margin: 2rem 0;
        }

        .cart-item {
            display: flex;
            align-items: center;
            padding: 1rem;
            border-bottom: 1px solid #eee;
        }

        .cart-item-image {
            width: 80px;
            height: 80px;
            background: linear-gradient(45deg, #f093fb 0%, #f5576c 100%);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.5rem;
            margin-right: 1rem;
        }

        .cart-item-info {
            flex: 1;
        }

        .cart-item-title {
            font-size: 1.1rem;
            margin-bottom: 0.5rem;
        }

        .cart-item-price {
            color: var(--primary);
            font-weight: bold;
        }

        .quantity-controls {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin: 0 2rem;
        }

        .quantity-btn {
            background: #f0f0f0;
            border: none;
            width: 30px;
            height: 30px;
            border-radius: 50%;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .cart-total {
            text-align: right;
            font-size: 1.5rem;
            font-weight: bold;
            margin: 2rem 0;
            color: var(--primary);
        }

        .checkout-btn {
            background: var(--success);
            color: white;
            border: none;
            padding: 1rem 2rem;
            border-radius: 25px;
            cursor: pointer;
            font-size: 1.2rem;
            width: 100%;
            transition: background 0.3s ease;
        }

        .checkout-btn:hover {
            background: #229954;
        }

        /* 支付模态框 */
        .payment-form {
            background: #f8f9fa;
            padding: 2rem;
            border-radius: 15px;
            margin-top: 2rem;
        }

        .payment-methods {
            display: flex;
            gap: 1rem;
            margin-bottom: 2rem;
        }

        .payment-method {
            flex: 1;
            padding: 1rem;
            border: 2px solid #e0e0e0;
            border-radius: 10px;
            text-align: center;
            cursor: pointer;
            transition: border-color 0.3s ease;
        }

        .payment-method.active {
            border-color: var(--primary);
            background: rgba(255, 107, 107, 0.1);
        }

        /* 响应式设计 */
        @media (max-width: 768px) {
            .nav-menu {
                display: none;
            }

            .hero h1 {
                font-size: 2rem;
            }

            .section-title {
                font-size: 2rem;
            }

            .contact-container {
                grid-template-columns: 1fr;
            }

            .products-grid,
            .life-gallery,
            .knowledge-grid {
                grid-template-columns: 1fr;
            }

            .modal-content {
                margin: 1rem;
                padding: 1rem;
            }
        }

        /* 隐藏类 */
        .hidden {
            display: none !important;
        }

        /* 成功消息 */
        .success-message {
            background: var(--success);
            color: white;
            padding: 1rem;
            border-radius: 10px;
            text-align: center;
            margin: 1rem 0;
        }

        /* 加载动画 */
        .loading {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid #f3f3f3;
            border-top: 3px solid var(--primary);
            border-radius: 50%;
            animation: spin 1s linear infinite;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body>
    <!-- 导航栏 -->
    <nav class="navbar">
        <div class="nav-container">
            <div class="logo">梦想生活馆</div>
            <ul class="nav-menu">
                <li><a href="#" class="nav-link" onclick="showSection('home')">首页</a></li>
                <li><a href="#" class="nav-link" onclick="showSection('products')">产品展示</a></li>
                <li><a href="#" class="nav-link" onclick="showSection('life')">生活分享</a></li>
                <li><a href="#" class="nav-link" onclick="showSection('knowledge')">知识更新</a></li>
                <li><a href="#" class="nav-link" onclick="showSection('contact')">联系我们</a></li>
            </ul>
            <div class="cart-icon" onclick="openCart()">
                <i class="fas fa-shopping-cart"></i>
                <span class="cart-count" id="cartCount">0</span>
            </div>
        </div>
    </nav>

    <!-- 主要内容 -->
    <div class="main-content">
        <!-- 首页 -->
        <section id="home" class="section">
            <div class="hero">
                <h1>欢迎来到梦想生活馆</h1>
                <p>发现美好生活，从这里开始。我们精心挑选每一件商品，只为给您带来最佳的生活体验。</p>
                <button class="cta-button" onclick="showSection('products')">开始购物</button>
            </div>
            
            <h2 class="section-title">精选推荐</h2>
            <div class="products-grid" id="featuredProducts">
                <!-- 精选产品将通过JavaScript加载 -->
            </div>
        </section>

        <!-- 产品展示 -->
        <section id="products" class="section hidden">
            <h2 class="section-title">产品展示</h2>
            <div class="products-grid" id="productsGrid">
                <!-- 产品将通过JavaScript加载 -->
            </div>
        </section>

        <!-- 生活分享 -->
        <section id="life" class="section hidden">
            <h2 class="section-title">生活分享</h2>
            <div class="life-gallery">
                <div class="life-card">
                    <div class="life-image">
                        <i class="fas fa-coffee"></i>
                    </div>
                    <div class="life-content">
                        <h3>早晨的咖啡时光</h3>
                        <p>每一个美好的早晨，从一杯香浓的咖啡开始。分享我们的咖啡文化，感受生活的温度。</p>
                    </div>
                </div>
                <div class="life-card">
                    <div class="life-image">
                        <i class="fas fa-book"></i>
                    </div>
                    <div class="life-content">
                        <h3>阅读的力量</h3>
                        <p>书籍是人类进步的阶梯。在这里，我们分享阅读的乐趣，推荐好书，共同成长。</p>
                    </div>
                </div>
                <div class="life-card">
                    <div class="life-image">
                        <i class="fas fa-seedling"></i>
                    </div>
                    <div class="life-content">
                        <h3>绿色生活</h3>
                        <p>环保从我做起。分享绿色生活的小贴士，让我们的地球变得更加美好。</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- 知识更新 -->
        <section id="knowledge" class="section hidden">
            <h2 class="section-title">知识更新</h2>
            <div class="knowledge-grid">
                <div class="knowledge-card">
                    <div class="knowledge-date">2024-01-15</div>
                    <h3 class="knowledge-title">如何选择适合自己的护肤品</h3>
                    <p>了解自己的肤质是选择护肤品的第一步。本文将详细介绍各种肤质的特点以及相应的护肤建议...</p>
                </div>
                <div class="knowledge-card">
                    <div class="knowledge-date">2024-01-10</div>
                    <h3 class="knowledge-title">居家收纳小技巧</h3>
                    <p>一个整洁的家能让人心情愉悦。分享一些实用的收纳技巧，让你的家变得更加整洁有序...</p>
                </div>
                <div class="knowledge-card">
                    <div class="knowledge-date">2024-01-05</div>
                    <h3 class="knowledge-title">健康生活从饮食开始</h3>
                    <p>合理的饮食搭配是健康生活的基础。让我们一起学习如何制定健康的饮食计划...</p>
                </div>
            </div>
        </section>

        <!-- 联系我们 -->
        <section id="contact" class="section hidden">
            <h2 class="section-title">联系我们</h2>
            <div class="contact-container">
                <div class="contact-form">
                    <h3>发送消息</h3>
                    <form id="contactForm">
                        <div class="form-group">
                            <label for="name">姓名</label>
                            <input type="text" id="name" name="name" required>
                        </div>
                        <div class="form-group">
                            <label for="email">邮箱</label>
                            <input type="email" id="email" name="email" required>
                        </div>
                        <div class="form-group">
                            <label for="message">留言</label>
                            <textarea id="message" name="message" rows="4" required></textarea>
                        </div>
                        <button type="submit" class="submit-btn">发送消息</button>
                    </form>
                </div>
                <div class="contact-info">
                    <h3>联系方式</h3>
                    <div class="info-item">
                        <i class="fas fa-map-marker-alt"></i>
                        <div>
                            <strong>地址</strong><br>
                            北京市朝阳区梦想大街123号
                        </div>
                    </div>
                    <div class="info-item">
                        <i class="fas fa-phone"></i>
                        <div>
                            <strong>电话</strong><br>
                            400-123-4567
                        </div>
                    </div>
                    <div class="info-item">
                        <i class="fas fa-envelope"></i>
                        <div>
                            <strong>邮箱</strong><br>
                            hello@dreamlife.com
                        </div>
                    </div>
                    <div class="info-item">
                        <i class="fas fa-clock"></i>
                        <div>
                            <strong>营业时间</strong><br>
                            周一至周日 9:00-21:00
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </div>

    <!-- 购物车模态框 -->
    <div id="cartModal" class="modal">
        <div class="modal-content">
            <span class="close-modal" onclick="closeCart()">&times;</span>
            <h2>购物车</h2>
            <div id="cartItems" class="cart-items">
                <!-- 购物车项目将通过JavaScript加载 -->
            </div>
            <div class="cart-total" id="cartTotal">总计: ¥0</div>
            <button class="checkout-btn" onclick="proceedToCheckout()">立即结算</button>
        </div>
    </div>

    <!-- 支付模态框 -->
    <div id="paymentModal" class="modal">
        <div class="modal-content">
            <span class="close-modal" onclick="closePayment()">&times;</span>
            <h2>支付订单</h2>
            <div class="payment-form">
                <div class="payment-methods">
                    <div class="payment-method active" onclick="selectPayment('wechat')">
                        <i class="fab fa-weixin" style="font-size: 2rem; color: #07c160;"></i>
                        <p>微信支付</p>
                    </div>
                    <div class="payment-method" onclick="selectPayment('alipay')">
                        <i class="fab fa-alipay" style="font-size: 2rem; color: #1677ff;"></i>
                        <p>支付宝</p>
                    </div>
                    <div class="payment-method" onclick="selectPayment('card')">
                        <i class="fas fa-credit-card" style="font-size: 2rem; color: #ff6b6b;"></i>
                        <p>银行卡</p>
                    </div>
                </div>
                
                <div id="paymentDetails">
                    <div class="form-group">
                        <label>收货人姓名</label>
                        <input type="text" id="shippingName" required>
                    </div>
                    <div class="form-group">
                        <label>收货地址</label>
                        <input type="text" id="shippingAddress" required>
                    </div>
                    <div class="form-group">
                        <label>联系电话</label>
                        <input type="tel" id="shippingPhone" required>
                    </div>
                </div>
                
                <button class="submit-btn" onclick="processPayment()">
                    <span id="paymentButtonText">确认支付 ¥0</span>
                </button>
            </div>
        </div>
    </div>

    <script>
        // 产品数据
        const products = [
            {
                id: 1,
                name: "智能保温杯",
                price: 199,
                description: "24小时恒温，智能温度显示，健康饮水好帮手",
                icon: "fas fa-mug-hot",
                category: "生活用品"
            },
            {
                id: 2,
                name: "香薰加湿器",
                price: 299,
                description: "静音加湿，香薰疗法，营造舒适居家环境",
                icon: "fas fa-spa",
                category: "居家用品"
            },
            {
                id: 3,
                name: "护眼台灯",
                price: 399,
                description: "护眼LED光源，多档调节，学习工作好伙伴",
                icon: "fas fa-lightbulb",
                category: "办公用品"
            },
            {
                id: 4,
                name: "按摩靠垫",
                price: 599,
                description: "多功能按摩，缓解疲劳，舒适生活必备",
                icon: "fas fa-chair",
                category: "健康用品"
            },
            {
                id: 5,
                name: "空气净化器",
                price: 899,
                description: "高效过滤，静音运行，守护家人健康",
                icon: "fas fa-wind",
                category: "家电用品"
            },
            {
                id: 6,
                name: "智能手环",
                price: 299,
                description: "健康监测，运动追踪，智能生活新体验",
                icon: "fas fa-heartbeat",
                category: "智能设备"
            }
        ];

        // 购物车数据
        let cart = JSON.parse(localStorage.getItem('cart')) || [];
        let currentPaymentMethod = 'wechat';

        // 初始化页面
        document.addEventListener('DOMContentLoaded', function() {
            loadFeaturedProducts();
            updateCartCount();
            
            // 联系表单提交
            document.getElementById('contactForm').addEventListener('submit', function(e) {
                e.preventDefault();
                alert('感谢您的留言！我们会尽快回复您。');
                this.reset();
            });
        });

        // 加载精选产品
        function loadFeaturedProducts() {
            const featuredContainer = document.getElementById('featuredProducts');
            const productsContainer = document.getElementById('productsGrid');
            
            // 首页显示3个精选产品
            const featuredProducts = products.slice(0, 3);
            featuredContainer.innerHTML = featuredProducts.map(product => createProductCard(product)).join('');
            
            // 产品页面显示所有产品
            productsContainer.innerHTML = products.map(product => createProductCard(product)).join('');
        }

        // 创建产品卡片
        function createProductCard(product) {
            return `
                <div class="product-card">
                    <div class="product-image">
                        <i class="${product.icon}"></i>
                    </div>
                    <div class="product-info">
                        <h3 class="product-title">${product.name}</h3>
                        <div class="product-price">¥${product.price}</div>
                        <p class="product-description">${product.description}</p>
                        <button class="add-to-cart" onclick="addToCart(${product.id})">
                            <i class="fas fa-shopping-cart"></i> 加入购物车
                        </button>
                    </div>
                </div>
            `;
        }

        // 显示不同部分
        function showSection(sectionId) {
            // 隐藏所有部分
            const sections = document.querySelectorAll('.section');
            sections.forEach(section => section.classList.add('hidden'));
            
            // 显示指定部分
            document.getElementById(sectionId).classList.remove('hidden');
        }

        // 添加到购物车
        function addToCart(productId) {
            const product = products.find(p => p.id === productId);
            const existingItem = cart.find(item => item.id === productId);
            
            if (existingItem) {
                existingItem.quantity += 1;
            } else {
                cart.push({
                    ...product,
                    quantity: 1
                });
            }
            
            localStorage.setItem('cart', JSON.stringify(cart));
            updateCartCount();
            alert('商品已添加到购物车！');
        }

        // 更新购物车数量
        function updateCartCount() {
            const count = cart.reduce((total, item) => total + item.quantity, 0);
            document.getElementById('cartCount').textContent = count;
        }

        // 打开购物车
        function openCart() {
            updateCartDisplay();
            document.getElementById('cartModal').style.display = 'block';
        }

        // 关闭购物车
        function closeCart() {
            document.getElementById('cartModal').style.display = 'none';
        }

        // 更新购物车显示
        function updateCartDisplay() {
            const cartItems = document.getElementById('cartItems');
            const cartTotal = document.getElementById('cartTotal');
            
            if (cart.length === 0) {
                cartItems.innerHTML = '<p style="text-align: center; color: #999;">购物车为空</p>';
                cartTotal.textContent = '总计: ¥0';
                return;
            }
            
            cartItems.innerHTML = cart.map(item => `
                <div class="cart-item">
                    <div class="cart-item-image">
                        <i class="${item.icon}"></i>
                    </div>
                    <div class="cart-item-info">
                        <div class="cart-item-title">${item.name}</div>
                        <div class="cart-item-price">¥${item.price}</div>
                    </div>
                    <div class="quantity-controls">
                        <button class="quantity-btn" onclick="updateQuantity(${item.id}, -1)">-</button>
                        <span>${item.quantity}</span>
                        <button class="quantity-btn" onclick="updateQuantity(${item.id}, 1)">+</button>
                    </div>
                    <div style="margin-left: auto; font-weight: bold;">
                        ¥${item.price * item.quantity}
                    </div>
                </div>
            `).join('');
            
            const total = cart.reduce((sum, item) => sum + item.price * item.quantity, 0);
            cartTotal.textContent = `总计: ¥${total}`;
        }

        // 更新商品数量
        function updateQuantity(productId, change) {
            const item = cart.find(item => item.id === productId);
            if (item) {
                item.quantity += change;
                if (item.quantity <= 0) {
                    cart = cart.filter(item => item.id !== productId);
                }
                localStorage.setItem('cart', JSON.stringify(cart));
                updateCartCount();
                updateCartDisplay();
            }
        }

        // 进入结算
        function proceedToCheckout() {
            if (cart.length === 0) {
                alert('购物车为空！');
                return;
            }
            closeCart();
            document.getElementById('paymentModal').style.display = 'block';
            updatePaymentTotal();
        }

        // 关闭支付
        function closePayment() {
            document.getElementById('paymentModal').style.display = 'none';
        }

        // 选择支付方式
        function selectPayment(method) {
            currentPaymentMethod = method;
            document.querySelectorAll('.payment-method').forEach(el => el.classList.remove('active'));
            event.target.closest('.payment-method').classList.add('active');
        }

        // 更新支付总额
        function updatePaymentTotal() {
            const total = cart.reduce((sum, item) => sum + item.price * item.quantity, 0);
            document.getElementById('paymentButtonText').textContent = `确认支付 ¥${total}`;
        }

        // 处理支付
        function processPayment() {
            const name = document.getElementById('shippingName').value;
            const address = document.getElementById('shippingAddress').value;
            const phone = document.getElementById('shippingPhone').value;
            
            if (!name || !address || !phone) {
                alert('请填写完整的收货信息！');
                return;
            }
            
            // 模拟支付处理
            const paymentButton = document.querySelector('.submit-btn');
            paymentButton.innerHTML = '<span class="loading"></span> 处理中...';
            paymentButton.disabled = true;
            
            setTimeout(() => {
                // 模拟支付成功
                alert(`支付成功！\n支付方式: ${getPaymentMethodName(currentPaymentMethod)}\n收货人: ${name}\n收货地址: ${address}\n联系电话: ${phone}\n\n我们会尽快为您安排发货，请注意查收！`);
                
                // 清空购物车
                cart = [];
                localStorage.removeItem('cart');
                updateCartCount();
                closePayment();
                
                // 重置按钮
                paymentButton.innerHTML = '<span id="paymentButtonText">确认支付 ¥0</span>';
                paymentButton.disabled = false;
                
                // 清空表单
                document.getElementById('shippingName').value = '';
                document.getElementById('shippingAddress').value = '';
                document.getElementById('shippingPhone').value = '';
                
            }, 3000);
        }

        // 获取支付方式名称
        function getPaymentMethodName(method) {
            const names = {
                'wechat': '微信支付',
                'alipay': '支付宝',
                'card': '银行卡'
            };
            return names[method] || '未知支付方式';
        }

        // 模态框外部点击关闭
        window.onclick = function(event) {
            const cartModal = document.getElementById('cartModal');
            const paymentModal = document.getElementById('paymentModal');
            
            if (event.target === cartModal) {
                closeCart();
            }
            if (event.target === paymentModal) {
                closePayment();
            }
        }

        // 平滑滚动到顶部
        function scrollToTop() {
            window.scrollTo({
                top: 0,
                behavior: 'smooth'
            });
        }

        // 页面切换时滚动到顶部
        document.querySelectorAll('.nav-link').forEach(link => {
            link.addEventListener('click', scrollToTop);
        });
    </script>
</body>
</html>
