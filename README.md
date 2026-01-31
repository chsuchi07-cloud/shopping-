# TechStore - Multi-Page E-Commerce Website

A complete e-commerce website with multiple pages, working shopping cart, and built-in forms.

## Files Included

### HTML Pages
1. **index.html** - Home page with featured products
2. **products.html** - All products page
3. **cart.html** - Shopping cart page
4. **checkout.html** - Checkout page with payment form
5. **success.html** - Order confirmation page
6. **about.html** - About us page
7. **contact.html** - Contact page with contact form

### CSS
- **styles.css** - Complete stylesheet for all pages

### JavaScript
- **products-data.js** - Product catalog data
- **cart.js** - Shopping cart management functions

## Features

### Working Forms
1. **Checkout Form** (checkout.html)
   - Shipping information (name, email, phone, address)
   - Payment information (card details)
   - Form validation
   - Order processing

2. **Contact Form** (contact.html)
   - Name, email, subject, message fields
   - Form validation
   - Submission handling

### Shopping Cart
- Add products to cart
- Update quantities
- Remove items
- Persistent storage (uses localStorage)
- Real-time cart count updates
- Order summary with subtotal, shipping, tax calculation

### Navigation
- Responsive navigation header
- Page linking between all sections
- Cart icon with item count

### Responsive Design
- Mobile-friendly layout
- Adapts to different screen sizes
- Touch-friendly buttons and forms

## How to Use

1. **Open the website:**
   - Simply open `index.html` in your web browser

2. **Navigate:**
   - Use the navigation menu to browse different pages
   - Click on "Shop Now" or "Products" to view items

3. **Shopping:**
   - Browse products on the Products page
   - Click "Add to Cart" on any product
   - View cart by clicking the cart icon in the header
   - Update quantities or remove items in the cart

4. **Checkout:**
   - Click "Proceed to Checkout" from the cart
   - Fill in shipping and payment information
   - Submit the form to complete the order
   - View order confirmation on success page

5. **Contact:**
   - Go to the Contact page
   - Fill in the contact form
   - Submit to send a message

## Technical Details

### Storage
- Uses `localStorage` to persist cart data
- Cart survives page refreshes
- Order data temporarily stored for confirmation page

### Form Validation
- HTML5 form validation
- Required field checks
- Email format validation
- Custom JavaScript validation

### Pricing Calculation
- Subtotal: Sum of all items
- Shipping: $15 (FREE for orders over $500)
- Tax: 8% of subtotal
- Total: Subtotal + Shipping + Tax

## Customization

### Adding Products
Edit `products-data.js` to add more products:
```javascript
{
    id: 9,
    name: "Product Name",
    price: 99.99,
    icon: "📦",
    description: "Product description"
}
```

### Changing Colors
Edit `styles.css` to change the color scheme:
- Primary: `#667eea`
- Secondary: `#764ba2`

### Modifying Forms
Edit the respective HTML files to add/remove form fields.

## Browser Compatibility
- Works on all modern browsers (Chrome, Firefox, Safari, Edge)
- Requires JavaScript enabled
- Uses localStorage (supported in all modern browsers)

## Notes
- This is a front-end only demo
- No actual payment processing
- No backend server required
- Form submissions show alerts (not sent to server)
- All data stored locally in browser

## Future Enhancements
- Backend integration for real payment processing
- User accounts and authentication
- Product search and filtering
- Product reviews and ratings
- Order history
- Email notifications
