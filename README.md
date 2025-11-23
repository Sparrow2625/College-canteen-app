# Multi-Store Canteen Ordering System

A comprehensive food ordering system that supports multiple stores, vendors, and real-time order management.

## 🏗️ System Architecture

### User Roles
1. **Students** - Browse stores, place orders, track deliveries
2. **Store Owners** - Manage their store, menu, and orders
3. **Admin** - Manage all stores and vendors
4. **Canteen Staff** - View and manage all orders across stores

### Key Features
- Multi-store support with individual vendor management
- Real-time order tracking and status updates
- Menu management with categories and pricing
- Combo deals and special offers
- User rating system for stores and items
- Store availability and working hours management
- Comprehensive order history and analytics

## 📁 File Structure

### Main Pages
- `index.html` - Main landing page with role selection
- `login.html` - User authentication system
- `multi-store-client.html` - Store browsing for students
- `store-menu.html` - Individual store menu and ordering
- `checkout.html` - Order completion and payment
- `dashboard.html` - Student order history and tracking

### Store Management
- `admin.html` - Admin panel for store management
- `store-login.html` - Store owner authentication
- `store-dashboard.html` - Store owner management panel

### Order Management
- `business.html` - Canteen staff order management
- `client.html` - Legacy single-store ordering (deprecated)

## 🚀 Getting Started

### 1. Initial Setup
Open `index.html` in a web browser to access the main landing page.

### 2. Admin Setup
1. Click "Admin Access" from the main page
2. Create stores and generate unique access keys for vendors
3. Configure store types, locations, and working hours

### 3. Store Owner Setup
1. Use the unique key provided by admin to access `store-login.html`
2. Complete store profile setup
3. Add menu items, combos, and special offers
4. Set availability and working hours

### 4. Student Usage
1. Click "Browse Stores" from the main page
2. Browse available stores and their menus
3. Add items to cart and proceed to checkout
4. Track order status in real-time

## 🔧 Technical Implementation

### Data Storage
- Uses localStorage for data persistence
- JSON-based data structure for stores, orders, and users
- Real-time updates through page refresh and localStorage events

### Key Data Structures

#### Stores
```javascript
{
  id: "unique_store_id",
  name: "Store Name",
  type: "waffles|frankies|chat|juices|snacks|meals|desserts|other",
  owner: {
    name: "Owner Name",
    email: "owner@example.com",
    phone: "1234567890"
  },
  location: "Building A, Floor 2",
  workingHours: {
    monday: "9:00 AM - 6:00 PM",
    // ... other days
  },
  menu: [
    {
      id: "item_id",
      name: "Item Name",
      description: "Item description",
      price: 10.99,
      category: "main|sides|drinks|desserts|snacks",
      available: true,
      prepTime: 15
    }
  ],
  combos: [
    {
      id: "combo_id",
      name: "Combo Name",
      description: "Combo description",
      items: ["Item 1", "Item 2"],
      price: 15.99,
      available: true
    }
  ],
  offers: [
    {
      id: "offer_id",
      title: "Offer Title",
      description: "Offer description",
      type: "percentage|fixed|buy1get1",
      value: "10",
      validity: "2024-12-31",
      available: true
    }
  ],
  ratings: {
    overall: 4.5,
    count: 25,
    items: {
      "Item Name": 4.2
    }
  },
  isActive: true
}
```

#### Orders
```javascript
{
  orderId: "ORD_timestamp",
  storeId: "store_id",
  storeName: "Store Name",
  items: [
    {
      itemId: "item_id",
      item: "Item Name",
      price: 10.99,
      quantity: 2,
      total: 21.98
    }
  ],
  subtotal: 21.98,
  tax: 2.20,
  total: 24.18,
  studentName: "Student Name",
  studentId: "STU123",
  studentPhone: "1234567890",
  deliveryLocation: "classroom|library|cafeteria|hostel|other",
  roomNumber: "Room 201",
  specialInstructions: "Extra napkins",
  paymentMethod: "cash|card|upi|wallet",
  status: "Pending|Preparing|Ready for Pickup|Completed|Cancelled",
  timestamp: "2024-01-01T12:00:00.000Z",
  statusHistory: [
    {
      status: "Pending",
      timestamp: "2024-01-01T12:00:00.000Z",
      note: "Order placed successfully"
    }
  ]
}
```

## 🎯 Core Features

### Store Management
- **Multi-store Support**: Unlimited number of stores with different types
- **Vendor Authentication**: Secure login system for store owners
- **Menu Management**: Dynamic menu with categories and pricing
- **Combo Creation**: Bundle items for special pricing
- **Offer System**: Create time-limited discounts and promotions
- **Availability Control**: Set working hours and temporary closures
- **Rating System**: Collect and display customer feedback

### Order Management
- **Real-time Tracking**: Live order status updates
- **Multi-store Orders**: Support for orders from different stores
- **Delivery Management**: Track delivery locations and preferences
- **Payment Options**: Multiple payment method support
- **Order History**: Comprehensive order tracking and analytics

### User Experience
- **Responsive Design**: Works on desktop, tablet, and mobile
- **Intuitive Navigation**: Easy-to-use interface for all user types
- **Search & Filter**: Find stores and items quickly
- **Cart Management**: Persistent shopping cart across sessions
- **Order Tracking**: Real-time status updates and notifications

## 🔐 Security Features

- **Role-based Access**: Different interfaces for different user types
- **Authentication**: Secure login system for all user types
- **Data Validation**: Input validation and sanitization
- **Session Management**: User session tracking and management

## 📱 Responsive Design

The system is fully responsive and works on:
- Desktop computers (1200px+)
- Tablets (768px - 1199px)
- Mobile devices (< 768px)

## 🎨 Design System

### Color Scheme
- **Primary**: Linear gradient (#f093fb to #f5576c)
- **Secondary**: Linear gradient (#4facfe to #00f2fe)
- **Accent**: Linear gradient (#667eea to #764ba2)
- **Success**: Green (#4caf50)
- **Warning**: Orange (#ff9800)
- **Error**: Red (#f44336)

### Typography
- **Font Family**: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif
- **Headings**: Bold weights with gradient colors
- **Body Text**: Regular weight with good contrast

### UI Components
- **Cards**: Rounded corners with subtle shadows
- **Buttons**: Gradient backgrounds with hover effects
- **Forms**: Clean input fields with focus states
- **Navigation**: Tab-based navigation for multiple sections

## 🔄 Workflow

### Student Workflow
1. Browse stores → Select store → View menu → Add to cart → Checkout → Track order
2. View order history → Rate items and stores → Reorder favorites

### Store Owner Workflow
1. Login → Manage menu → Update prices → Create combos → Set offers → Process orders
2. View analytics → Update store information → Manage availability

### Admin Workflow
1. Login → Create stores → Manage vendors → Monitor system → Generate reports
2. User management → System configuration → Performance monitoring

### Canteen Staff Workflow
1. Login → View all orders → Update status → Coordinate deliveries → Handle issues
2. Order tracking → Communication with students → Store coordination

## 🚀 Future Enhancements

### Planned Features
- **Push Notifications**: Real-time order updates
- **Payment Integration**: Online payment processing
- **Delivery Tracking**: GPS-based delivery tracking
- **Analytics Dashboard**: Advanced reporting and insights
- **Mobile App**: Native mobile applications
- **API Integration**: Third-party service integrations

### Technical Improvements
- **Database Integration**: Replace localStorage with proper database
- **Real-time Updates**: WebSocket implementation for live updates
- **Caching System**: Improve performance with intelligent caching
- **Security Enhancements**: Advanced security measures
- **Testing Suite**: Comprehensive automated testing

## 📞 Support

For issues, questions, or feature requests, please refer to the system documentation or contact the development team.

---

**Version**: 1.0.0  
**Last Updated**: 2024  
**Technology Stack**: HTML5, CSS3, JavaScript, localStorage  
**Browser Support**: Modern browsers (Chrome, Firefox, Safari, Edge)
