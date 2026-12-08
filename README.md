 Razorpay Payment Gateway Integration 💳

A backend-focused payment gateway integration project demonstrating how to integrate Razorpay into a Node.js application to handle online payments securely.

The project covers order creation, payment checkout, payment verification, and backend API integration using Razorpay.

 🚀 Features

- **Razorpay Integration:** Integrated Razorpay payment gateway for online transactions.
- **Order Creation:** Create payment orders through backend APIs.
- **Payment Checkout:** Initiate payments using the Razorpay Checkout interface.
- **Payment Verification:** Verify payment signatures on the backend.
- **REST API Integration:** Handle payment-related operations using Express.js.
- **Environment Configuration:** Securely manage API credentials using environment variables.

 🛠️ Tech Stack

- Node.js
- Express.js
- JavaScript
- Razorpay API
- REST APIs
- HTML, CSS, JavaScript (if applicable)
- Git & GitHub

 ⚙️ Getting Started

 Prerequisites

- Node.js and npm
- Razorpay account
- Razorpay Test API Keys

 1. Clone the Repository

```bash
git clone https://github.com/subham-20000901/razorpay-payment-gateway-test.git

cd razorpay-payment-gateway-test
```

 2. Install Dependencies

```bash
npm install
```

 3. Configure Environment Variables

Create a `.env` file in the root directory:

```env
PORT=5000
RAZORPAY_KEY_ID=your_razorpay_test_key_id
RAZORPAY_KEY_SECRET=your_razorpay_test_key_secret
```

Never commit your actual API credentials to GitHub.

 4. Start the Server

```bash
npm run dev
```

Or, if your project uses a different start script:

```bash
npm start
```

 🔄 Payment Flow

1. User initiates a payment.
2. Frontend sends a request to the backend.
3. Backend creates an order using the Razorpay API.
4. Razorpay Checkout opens for payment.
5. User completes the payment.
6. Backend verifies the payment signature.
7. Payment verification result is returned to the frontend.

 🔐 Security Considerations

- Keep Razorpay API secrets on the backend.
- Never expose secret keys in frontend code.
- Verify payment signatures on the server.
- Use environment variables for sensitive credentials.
- Use Razorpay Test Mode while developing.

 🎯 Learning Outcomes

Through this project, I explored:

- Third-party payment gateway integration.
- Backend API development using Express.js.
- Order creation and payment lifecycle.
- Payment signature verification.
- Secure environment variable management.

 👨‍💻 Author

Subham Sinha

Full Stack Developer (MERN)

- GitHub: [subham-20000901](https://github.com/subham-20000901)
- Portfolio: [Visit Portfolio](https://subham-sinha-portfolio.vercel.app/)

---

⭐ If you find this project useful, consider giving it a star!
