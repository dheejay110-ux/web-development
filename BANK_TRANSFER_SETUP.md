# Bank Transfer Payment System - Setup & Implementation Guide

## Overview

This document provides comprehensive instructions for implementing and managing the bank transfer payment method on your e-commerce website. The system allows customers to transfer funds directly to your business account via their bank's online portal.

## Table of Contents

1. [System Architecture](#system-architecture)
2. [Database Setup](#database-setup)
3. [Backend Implementation](#backend-implementation)
4. [Frontend Implementation](#frontend-implementation)
5. [Admin Panel Usage](#admin-panel-usage)
6. [Customer Flow](#customer-flow)
7. [Payment Verification](#payment-verification)
8. [Security Considerations](#security-considerations)
9. [Testing Guide](#testing-guide)

---

## System Architecture

### Components

```
Frontend (TechStore.html)
├── Bank Selection UI
├── Payment Instructions Display
└── Order Management

Backend (Express Server)
├── Banks API Endpoints
├── Order Management Endpoints
└── Admin Management Routes

Database (SQLite)
├── banks table
└── orders table
```

### Data Flow

1. **Customer Checkout**: Customer selects "Bank Transfer" and chooses their bank
2. **Order Creation**: Order is created in the database with "pending" status
3. **Bank Redirect**: Customer is redirected to their bank's login page
4. **Manual Transfer**: Customer completes the transfer manually
5. **Payment Verification**: Admin verifies receipt and updates order status

---

## Database Setup

### Tables Created

#### 1. Banks Table
```sql
CREATE TABLE banks (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  code TEXT UNIQUE NOT NULL,
  logoUrl TEXT,
  loginUrl TEXT NOT NULL,
  accountNumber TEXT,
  accountName TEXT,
  swiftCode TEXT,
  isActive BOOLEAN DEFAULT 1,
  displayOrder INTEGER DEFAULT 0,
  createdAt DATETIME DEFAULT CURRENT_TIMESTAMP,
  updatedAt DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

#### 2. Orders Table
```sql
CREATE TABLE orders (
  id TEXT PRIMARY KEY,
  userId TEXT NOT NULL,
  customerName TEXT NOT NULL,
  customerEmail TEXT NOT NULL,
  customerPhone TEXT,
  customerAddress TEXT NOT NULL,
  items TEXT NOT NULL,
  subtotal REAL NOT NULL,
  shipping REAL NOT NULL,
  tax REAL NOT NULL,
  total REAL NOT NULL,
  paymentMethod TEXT DEFAULT 'bank-transfer',
  bankId TEXT,
  orderStatus TEXT DEFAULT 'pending',
  referenceNumber TEXT UNIQUE NOT NULL,
  notes TEXT,
  createdAt DATETIME DEFAULT CURRENT_TIMESTAMP,
  updatedAt DATETIME DEFAULT CURRENT_TIMESTAMP,
  verifiedAt DATETIME,
  FOREIGN KEY(userId) REFERENCES users(id),
  FOREIGN KEY(bankId) REFERENCES banks(id)
);
```

---

## Backend Implementation

### API Endpoints

#### Bank Management

**GET /api/banks**
- Returns all active banks
- No authentication required
- Response:
```json
[
  {
    "id": "bank-001",
    "name": "First Bank",
    "code": "FB",
    "logoUrl": "https://...",
    "loginUrl": "https://www.firstbanknigeria.com/login",
    "displayOrder": 0
  }
]
```

**GET /api/banks/:id**
- Returns specific bank details
- No authentication required

**POST /api/admin/banks**
- Add new bank (admin only)
- Request body:
```json
{
  "name": "First Bank",
  "code": "FB",
  "logoUrl": "https://...",
  "loginUrl": "https://www.firstbanknigeria.com/login",
  "accountNumber": "1234567890",
  "accountName": "TechStore Ltd",
  "swiftCode": "FBNGNGLA"
}
```

**PUT /api/admin/banks/:id**
- Update bank details (admin only)

**DELETE /api/admin/banks/:id**
- Soft delete bank (admin only)

#### Order Management

**POST /api/orders**
- Create new order
- Requires authentication
- Request body:
```json
{
  "customerName": "John Doe",
  "customerEmail": "john@example.com",
  "customerPhone": "+234...",
  "customerAddress": "123 Main St",
  "items": [
    { "id": 1, "name": "Product", "qty": 1, "price": 100 }
  ],
  "subtotal": 100,
  "shipping": 10,
  "tax": 8.8,
  "total": 118.8,
  "bankId": "bank-001"
}
```

**GET /api/orders/:id**
- Get order details
- Requires authentication

**GET /api/user/orders**
- Get user's orders
- Requires authentication

**GET /api/admin/orders**
- Get all orders (admin only)
- Query params: status, search

**PUT /api/admin/orders/:id/verify**
- Mark order as verified (admin only)

**PUT /api/admin/orders/:id/status**
- Update order status (admin only)

---

## Frontend Implementation

### 1. Checkout Modal Components

**Bank Selection Section**
- Displays available banks from API
- Shows bank logos and names
- Single selection (radio-like behavior)
- Visual feedback for selected bank

**Payment Instructions Display**
- Account holder name
- Account number (masked format recommended for security)
- Selected bank name
- Generated reference number
- Instructions text

### 2. JavaScript Functions

**loadBanksForCheckout()**
```javascript
// Fetches banks from /api/banks
// Renders bank selection UI
// Falls back to hardcoded banks if API fails
```

**selectBank(bank, element)**
```javascript
// Sets selectedBank global variable
// Updates payment instructions
// Enables checkout button
```

**processCheckout(form)**
```javascript
// Validates form data
// Generates reference number
// Redirects to bank login URL
// Creates order record
// Shows confirmation messages
```

### 3. User Experience Flow

```
1. Customer fills checkout form
   ↓
2. Customer selects bank from list
   ↓
3. Payment instructions appear with reference number
   ↓
4. Customer submits order
   ↓
5. Confirmation dialog shown
   ↓
6. Bank login URL opens in new tab
   ↓
7. Customer logs in and makes transfer
   ↓
8. Customer returns to website
   ↓
9. Order status shows as "pending"
   ↓
10. Admin verifies payment (later)
```

---

## Admin Panel Usage

### Bank Management Section

**Access**: Admin Dashboard > Bank Management

#### Add Bank
1. Click "Add Bank" button
2. Fill in bank details:
   - Bank Name (required)
   - Bank Code (required, unique)
   - Logo URL (optional, image or emoji)
   - Login URL (required, must be HTTPS)
   - Account Number (optional)
   - Account Name (optional)
   - SWIFT Code (optional)
3. Click "Save Bank"

#### Edit Bank
1. Find bank in list
2. Click "Edit" button
3. Modify details
4. Click "Save Changes"

#### Delete Bank
1. Find bank in list
2. Click "Delete" button
3. Confirm deletion (soft delete - can be reactivated)

#### Reorder Banks
1. Use drag-and-drop or order fields
2. Banks display in order on checkout

### Order Management Section

**Access**: Admin Dashboard > Order Management

#### View Pending Orders
1. Filter by status: "pending"
2. View customer details and items
3. See generated reference number

#### Verify Payment
1. Customer makes transfer
2. Admin verifies receipt in bank account
3. Click "Verify Payment" button
4. Add optional notes
5. Order status changes to "verified"

#### Update Order Status
1. Select order from list
2. Click "Update Status"
3. Choose new status:
   - pending: Awaiting payment
   - verified: Payment received
   - processing: Being packed
   - shipped: In transit
   - completed: Delivered
   - cancelled: Order cancelled

---

## Customer Flow

### Step 1: Browse and Add to Cart
- Customer browses products
- Adds items to cart
- Proceeds to checkout

### Step 2: Enter Details
- Full name (required)
- Email (required)
- Phone (optional)
- Shipping address (required)

### Step 3: Select Bank
- Views list of available banks
- Reads clear bank logos/names
- Selects their bank
- **Payment instructions appear automatically**

### Step 4: Review & Confirm
- Reviews order total
- Sees reference number
- Reviews payment details
- Clicks "Transfer via [Bank Name]"

### Step 5: Bank Transfer
- Redirected to bank login page (new tab)
- Logs in to online banking
- Initiates transfer with provided details:
  - Account: TechStore Limited
  - Account Number: [Business Account]
  - Amount: [Total in NGN]
  - **Reference: [Generated Reference Number]**
- Completes transfer

### Step 6: Return to Website
- Returns to website (original tab)
- Sees order confirmation
- Receives email with order details
- Order shows as "pending" in account

### Step 7: Await Verification
- Admin verifies payment receipt
- Order status updates to "verified"
- Fulfillment process begins
- Customer receives fulfillment updates

---

## Payment Verification

### Admin Verification Process

**Recommended Approach:**
1. Set up bank alerts for transfers to business account
2. When payment received, verify:
   - Amount matches order total
   - Reference number is correct and unique
   - Timestamp is recent
3. Mark order as verified in dashboard
4. Proceed with fulfillment

### Order Status Workflow

```
pending
   ↓ (Payment verified)
verified
   ↓ (Processing starts)
processing
   ↓ (Shipped)
shipped
   ↓ (Delivered)
completed

OR (at any point)
   ↓
cancelled
```

### Automated Verification (Future Enhancement)

```javascript
// Could be implemented with:
// 1. Webhook integration with payment gateway
// 2. Scheduled bank API sync
// 3. Manual admin notification system
```

---

## Security Considerations

### 1. Bank Login URLs
- **Always use HTTPS** - Validate loginUrl starts with https://
- **Whitelist banks** - Only registered banks are displayed
- **Open in new tab** - Customer authentication happens on bank's server

### 2. Sensitive Data
- **Never store credentials** - No bank login details stored server-side
- **Reference numbers** - Generate secure, unique identifiers
- **Mask account numbers** - Display as: 1234****890
- **HTTPS only** - Entire site must use SSL/TLS

### 3. Database Security
- **Parameterized queries** - All SQL queries use parameters (implemented)
- **Authentication** - Bank management requires admin token
- **Validation** - All inputs validated before storage
- **Audit trail** - Track who modifies bank data

### 4. API Security
- **Rate limiting** - Implement rate limits on order creation
- **CORS** - Configure appropriate CORS policies
- **Input validation** - Validate all request parameters
- **Error handling** - Don't expose sensitive info in error messages

### 5. Order Security
- **Reference number** - Unguessable (timestamp + random)
- **User isolation** - Users can only view their own orders
- **Admin verification** - Manual human verification of payments

---

## Testing Guide

### Unit Testing

**Test Bank Loading**
```javascript
// Test /api/banks endpoint
fetch('/api/banks').then(r => r.json()).then(banks => {
  console.assert(Array.isArray(banks), 'Should return array');
  console.assert(banks[0].loginUrl.startsWith('https'), 'Should be HTTPS');
});
```

**Test Bank Selection**
```javascript
// Test selectBank function
selectBank(testBank, testElement);
console.assert(selectedBank.id === testBank.id, 'Bank should be selected');
console.assert(document.getElementById('checkout-send').disabled === false, 'Button should be enabled');
```

**Test Order Creation**
```javascript
// Test POST /api/orders
fetch('/api/orders', {
  method: 'POST',
  headers: { 
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`
  },
  body: JSON.stringify(testOrder)
}).then(r => r.json()).then(data => {
  console.assert(data.orderId, 'Should return order ID');
  console.assert(data.referenceNumber, 'Should return reference number');
});
```

### Integration Testing

**Test Customer Flow**
1. ✅ Load checkout modal
2. ✅ Fetch banks from API
3. ✅ Display banks correctly
4. ✅ Select bank and update UI
5. ✅ Submit form
6. ✅ Generate reference number
7. ✅ Open bank URL in new tab
8. ✅ Show confirmation message
9. ✅ Clear cart

**Test Admin Flow**
1. ✅ Add bank via API
2. ✅ Verify bank appears in checkout
3. ✅ Edit bank details
4. ✅ Delete/deactivate bank
5. ✅ View pending orders
6. ✅ Verify payment
7. ✅ Update order status

### Manual Testing Checklist

- [ ] Banks display with correct logos
- [ ] Bank selection works smoothly
- [ ] Payment instructions update when bank selected
- [ ] Reference number is unique and formatted correctly
- [ ] Bank URL opens in new tab without blocking
- [ ] Checkout button is disabled until bank selected
- [ ] Form validation works (required fields)
- [ ] Cart clears after successful checkout
- [ ] Order appears in admin panel as pending
- [ ] Admin can mark as verified
- [ ] Order status changes propagate to user account
- [ ] Email notifications sent (optional)

### Cross-Browser Testing
- Chrome/Edge (Chromium-based)
- Firefox
- Safari
- Mobile browsers (iOS Safari, Chrome Mobile)

### Security Testing
- [ ] No sensitive data in API responses
- [ ] Bank URLs are HTTPS only
- [ ] Authentication required for admin endpoints
- [ ] User can't access other users' orders
- [ ] Reference numbers are random and unique
- [ ] SQL injection prevented (parameterized queries)
- [ ] XSS prevention in bank name/description display

---

## Configuration

### Store Information
Update these constants in `techstore.html`:

```javascript
const STORE_ACCOUNT_NAME = 'TechStore Limited';
const STORE_ACCOUNT_NUMBER = '1234567890';
const STORE_REFERENCE_NUMBER_PREFIX = 'TECH';
```

### Currency Settings
```javascript
const currencySettings = {
  locale: 'en-NG',
  currency: 'NGN',
  rate: 1500  // Update with current USD to NGN rate
};
```

### Bank Data
Add banks via admin panel or initialize with default banks:

```javascript
const defaultBanks = [
  {
    name: 'First Bank',
    code: 'FB',
    loginUrl: 'https://www.firstbanknigeria.com/login'
  },
  {
    name: 'GTBank',
    code: 'GT',
    loginUrl: 'https://www.gtbank.com/login'
  }
  // ... more banks
];
```

---

## Troubleshooting

### Banks Not Loading
**Issue**: Banks list appears empty on checkout
**Solutions**:
1. Check `/api/banks` endpoint is working
2. Verify banks exist in database
3. Check isActive flag is 1
4. Look at browser console for errors
5. Check CORS settings if API is on different domain

### Reference Number Not Generating
**Issue**: Payment instructions show "PENDING" for reference
**Solutions**:
1. Check JavaScript console for errors
2. Verify `STORE_REFERENCE_NUMBER_PREFIX` is set
3. Check Date.now() function works
4. Verify form submission is triggered

### Order Not Created
**Issue**: Order doesn't appear in admin panel
**Solutions**:
1. Check user is authenticated (token is valid)
2. Verify `/api/orders` endpoint is working
3. Check request body format
4. Look for 400/500 errors in browser DevTools
5. Verify database tables exist

### Bank Redirect Not Working
**Issue**: Clicking "Transfer via Bank" doesn't open bank website
**Solutions**:
1. Check loginUrl is HTTPS
2. Verify URL is correct (check in database)
3. Check popup blocker settings
4. Verify bank URL is still active
5. Test direct link in browser address bar

---

## Future Enhancements

### Planned Features
1. **Automatic Payment Verification**
   - Bank API integration
   - Webhook support
   - Scheduled reconciliation

2. **Enhanced Analytics**
   - Payment status dashboard
   - Revenue reports
   - Bank transfer trends

3. **Customer Notifications**
   - Email confirmations
   - SMS verification codes
   - Delivery updates

4. **Payment Methods**
   - Add Paystack integration
   - Add card payment support
   - Add mobile money providers

5. **Compliance**
   - PCI DSS compliance
   - GDPR data handling
   - Tax reporting

---

## Support & Documentation

For issues or questions:
1. Check browser console for errors
2. Review server logs
3. Check database table contents
4. Test endpoints with Postman
5. Review security checklist

---

## Version History

- **v1.0** (Dec 2025): Initial implementation
  - Bank management API
  - Order creation and tracking
  - Admin verification interface
  - Customer checkout flow

---

**Last Updated**: December 2025
**Maintained By**: Development Team
**Status**: Production Ready
