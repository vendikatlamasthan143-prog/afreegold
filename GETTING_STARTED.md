# Getting Started with afreegold

## 🎯 What is afreegold?

afreegold is a complete full-stack modern luxury eCommerce platform for premium tea and herbal products. It combines a beautiful React frontend with Firebase backend services to deliver a seamless shopping experience.

## 🚀 Quick Setup (5 minutes)

### Step 1: Clone & Install
```bash
git clone https://github.com/vendikatlamasthan143-prog/afreegold.git
cd afreegold
npm install
```

### Step 2: Firebase Setup
1. Create account at [firebase.google.com](https://firebase.google.com)
2. Create new project
3. Get your config from Project Settings
4. Update `src/config/firebase.js`:

```javascript
const firebaseConfig = {
  apiKey: "YOUR_KEY",
  authDomain: "YOUR_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_BUCKET",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

### Step 3: Enable Firestore
1. Go to Firestore in Firebase Console
2. Create database in production mode
3. Copy security rules from `FIRESTORE_RULES.md`

### Step 4: Enable Authentication
1. Go to Authentication in Firebase Console
2. Enable Email/Password sign-in

### Step 5: Start Development
```bash
npm run dev
```

Visit `http://localhost:3000`

## 📦 Project Structure

```
src/
├── components/     # Reusable UI components
├── pages/         # Full page components (9 pages)
├── context/       # Firebase auth & cart context
├── config/        # Firebase configuration
├── data/          # Product data (15 teas)
└── App.jsx        # Main routing
```

## 🛍️ 15 Premium Tea Products

### Leaf Category
1. **Royal Leaf** - Premium whole leaf (₹599)
2. **Emerald Reserve** - Rare emerald-colored leaves (₹799)
3. **Forest Bliss** - Woodland herbs blend (₹649)
4. **Golden Leaf Select** - Hand-picked golden tips (₹899)
5. **Heritage Leaf** - Traditional recipe (₹549)

### Dust Category
6. **Strong Dust Classic** - Bold & robust (₹399)
7. **Gold Dust Premium** - Fine dust particles (₹549)
8. **Morning Kick Dust** - Energizing blend (₹449)
9. **Royal Brew Dust** - Premium quality (₹649)
10. **Daily Rich Dust** - Full-bodied (₹499)

Plus 5 more bestsellers and limited editions!

## 💎 Design System

### Colors (60-30-10 Rule)
- **60% Green** (#0B3D2E) - Backgrounds
- **30% Cream** (#FDFBD4) - Content
- **10% Gold** (#EFBF04) - Highlights

### Typography
- **Headings**: Playfair Display (elegant serif)
- **Body**: Poppins (clean sans-serif)

## 📄 9 Complete Pages

1. **Home** - Hero, featured products, testimonials
2. **Catalog** - Product grid with filters & search
3. **Product Detail** - Full product info, variants
4. **Cart** - Shopping cart management
5. **Checkout** - Shipping form, order summary
6. **Login** - Email/password authentication
7. **Signup** - New user registration
8. **About** - Brand story, team, timeline
9. **Contact** - Contact form, FAQ

## 🔥 Key Features

### Authentication
```javascript
// Sign up
const user = await signup(email, password, name);

// Login
const user = await login(email, password);

// Logout
await logout();
```

### Shopping Cart
```javascript
// Add to cart
await addToCart(productId, quantity, variant, product);

// Remove from cart
await removeFromCart(cartId);

// Update quantity
await updateCartItem(cartId, newQuantity);
```

### Orders
```javascript
// Place order
const orderId = await placeOrder(orderData);

// Fetch orders
await fetchOrders(userId);
```

## 📊 Firestore Collections

### users
```
{
  uid: string,
  name: string,
  email: string,
  createdAt: timestamp
}
```

### products
```
{
  id: string,
  name: string,
  category: "Leaf" | "Dust",
  description: string,
  image: string,
  basePrice: number,
  variants: {
    "100g": number,
    "250g": number,
    "500g": number
  },
  bestseller: boolean,
  limited: boolean,
  rating: number,
  reviews: number
}
```

### cart
```
{
  userId: string,
  productId: string,
  quantity: number,
  variant: "100g" | "250g" | "500g",
  product: {...},
  addedAt: timestamp
}
```

### orders
```
{
  userId: string,
  items: [...],
  totalPrice: number,
  shippingAddress: string,
  phone: string,
  paymentMethod: "cod" | "online",
  status: "pending" | "shipped" | "delivered",
  createdAt: timestamp
}
```

## 🎨 Responsive Design

- **Mobile** < 768px - Full width, single column
- **Tablet** 768px-1024px - 2 columns
- **Desktop** > 1024px - 3 columns, optimized layout

## 🔐 Security Features

- Firebase Authentication for user security
- Firestore security rules for data protection
- Environment variables for sensitive config
- HTTPS by default on all deployment platforms

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## ⚡ Performance

- Code splitting with React Router
- Lazy loaded images
- Optimized CSS with Tailwind
- Fast development with Vite
- Production builds < 300KB

## 🐛 Common Issues

### Products not showing?
- Check products in Firestore Console
- Verify collection structure matches `products.js`

### Cart not persisting?
- Ensure user is logged in
- Check Firestore security rules

### Firebase connection error?
- Verify API key in `src/config/firebase.js`
- Check Firebase Console credentials

### Can't sign up?
- Enable Email/Password in Firebase Authentication
- Check browser console for errors

## 📚 Learn More

- [React Docs](https://react.dev)
- [Firebase Docs](https://firebase.google.com/docs)
- [Tailwind CSS](https://tailwindcss.com)
- [Vite Docs](https://vitejs.dev)

## 🚀 Next Steps

1. Customize product data in `src/data/products.js`
2. Add payment gateway integration
3. Setup email notifications
4. Configure analytics
5. Deploy to production

## 💡 Tips

- Use React DevTools for debugging
- Check Firebase Console for real-time data updates
- Monitor Firestore usage and costs
- Test on mobile devices regularly
- Use lighthouse for performance audits

## 🤝 Contributing

Feel free to fork and contribute!

## 📞 Support

Email: hello@afreegold.com

---

**Happy tea shopping! ☕✨**
