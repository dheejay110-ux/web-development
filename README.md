# TechStore E-commerce Platform
## Payment Notification System Setup

A complete Nigerian tech store with **NGN pricing**, **Paystack integration**, **Bank Transfer support**, and **automated email notifications**.

---

## Features

✅ **Nigerian Naira (NGN) Pricing** - Automatic USD → NGN conversion (customizable rate)
✅ **Multiple Payment Methods**:
   - Paystack (inline checkout)
   - Bank Transfer (8 Nigerian banks)
   - Manual payment via email
✅ **Automated Email Notifications** - Store owner notified of every payment
✅ **Dynamic Cart** - Real-time totals, add/remove items, quantity adjustment
✅ **Professional Checkout Flow** - Multi-step modal with customer details
✅ **Realistic Product Images** - Unsplash integration
✅ **Mobile Responsive** - Works on all devices

---

## Setup Instructions

### 1. Frontend (HTML Only)
The frontend is ready to use immediately:

```bash
cd "C:\Users\ADMIN\Desktop\web development"
python -m http.server 8000
```

Open **http://localhost:8000/techstore.html** in your browser.

### 2. Backend Setup (Node.js Payment Notifications)

#### Install Dependencies
```bash
cd "C:\Users\ADMIN\Desktop\web development"
npm install
```

This installs:
- `express` - Web server
- `nodemailer` - Email sending
- `cors` - Cross-origin requests
- `dotenv` - Environment variables
- `body-parser` - JSON parsing

#### Configure Email

**Step 1: Create Gmail App Password**
1. Go to https://myaccount.google.com/apppasswords
2. Select **Mail** and **Windows Computer**
3. Copy the generated 16-character password

**Step 2: Update `.env` file**
```
EMAIL_USER=your-email@gmail.com
EMAIL_PASSWORD=xxxx-xxxx-xxxx-xxxx  (16-char password from above)
PORT=3000
STORE_OWNER_EMAIL=dheejay110@gmail.com
```

#### Customize Bank Account (Optional)
In `techstore.html`, find the bank selector dropdown and update:
```html
<span id="bank-acct-num" style="font-weight:bold; color:#e74c3c;">7089863756</span>
```
(Currently set to: 7089863756)

#### Start the Backend Server
```bash
npm start
```

You should see:
```
🚀 TechStore Payment Server running on http://localhost:3000
Store owner email: dheejay110@gmail.com
Test email: http://localhost:3000/test-email
```

#### Test Email Setup (Optional)
```bash
curl http://localhost:3000/test-email
```
This sends a test email to verify everything is working.

---

## Running Both Frontend & Backend

**Terminal 1 - Start Backend:**
```bash
cd "C:\Users\ADMIN\Desktop\web development"
npm start
```

**Terminal 2 - Start Frontend:**
```bash
cd "C:\Users\ADMIN\Desktop\web development"
python -m http.server 8000
```

Then open: **http://localhost:8000/techstore.html**

---

## Payment Flow

### Bank Transfer:
1. Add items → Checkout
2. Click "Bank Transfer"
3. Select your preferred Nigerian bank
4. Copy reference number
5. Complete the transfer
6. Confirm on website
7. **Store owner receives automated email with all details**

### Paystack:
1. Add items → Checkout
2. Click "Pay with Paystack"
3. Complete payment in Paystack popup
4. **Store owner receives automated email with transaction reference**

### Manual Email:
1. Add items → Checkout
2. Enter details → "Send Order (open mail)"
3. **No automated notification (use bank transfer for auto-notify)**

---

## Configuration

### Customize Exchange Rate
In `techstore.html`, find:
```javascript
const currencySettings = {
    locale: 'en-NG',
    currency: 'NGN',
    rate: 1500 // Change this to current USD → NGN rate
};
```

### Add Your Paystack Key
In `techstore.html`, find:
```javascript
const PAYSTACK_PUBLIC_KEY = 'PAYSTACK_PUBLIC_KEY_HERE';
```
Replace with your actual Paystack public key from https://dashboard.paystack.com

### Customize Bank Details
Update in the bank-transfer-modal section:
- Account Name: `TechStore Nigeria`
- Account Number: `7089863756`
- Select from 8 predefined Nigerian banks

---

## Email Notifications Received by Store Owner

### Bank Transfer Notification:
- Customer name, email, phone, address
- Itemized order with quantities
- Totals (subtotal, shipping, tax)
- Bank transfer reference number
- Bank account provided to customer
- Manual verification required

### Paystack Notification:
- ✅ Payment status: SUCCESSFUL
- Customer details
- Itemized order
- Transaction reference
- Amount paid
- Ready for order fulfillment

---

## Troubleshooting

### Backend not sending emails?
1. Check `.env` file exists and has correct credentials
2. Verify Gmail App Password is correct (not regular password)
3. Run test: `curl http://localhost:3000/test-email`
4. Check firewall/antivirus allows outbound SMTP

### Frontend not finding backend?
- Ensure backend is running on `http://localhost:3000`
- Check browser console for CORS errors
- If backend offline, notifications gracefully fail (cart still clears)

### Paystack not opening?
- Replace placeholder public key with your actual key
- Use test key for development

### Email not received?
- Check spam/promotions folder
- Verify sender email in `.env` matches Gmail account
- Check Gmail allows "Less secure apps" or verify App Password

---

## Project Structure

```
web development/
├── techstore.html          # Main frontend (standalone)
├── server.js              # Backend notification server
├── package.json           # Node.js dependencies
├── .env                   # Email configuration (DO NOT COMMIT)
└── README.md             # This file
```

---

## Security Notes

1. **Never commit `.env` file** to version control (contains sensitive credentials)
2. **Use App Passwords** for Gmail, not your main password
3. **Backend only accessible locally** by default (http://localhost:3000)
4. **Paystack transactions verified server-side** (production recommendations included in code)
5. **Bank transfer requires manual verification** before fulfillment

---

## Next Steps (Optional Enhancements)

- [ ] Deploy backend to Heroku/Railway/Render
- [ ] Integrate SMS notifications
- [ ] Add order tracking system
- [ ] Implement customer login/registration
- [ ] Add inventory management
- [ ] Setup automated order confirmation emails to customers
- [ ] Add more payment methods (Flutterwave, Monnify)
- [ ] Create admin dashboard

---

## Support

For issues or questions:
- Check Gmail settings: https://myaccount.google.com/security
- Paystack docs: https://paystack.com/docs
- Node.js troubleshooting: Run `node -v` to verify installation

---

**TechStore © 2025 - Nigeria's Tech E-commerce Platform**
