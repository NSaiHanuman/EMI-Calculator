# 💰 EMI Calculator

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

A clean, responsive, single-page web application designed to calculate the **Equal Monthly Installment (EMI)** for any loan. It's built entirely with client-side technologies, making it fast, light, and easy to deploy.

## ✨ Key Features

* **Accurate Calculation:** Implements the standard financial formula to compute the EMI, Total Interest Payable, and Total Payment.
* **Intuitive Interface:** A clean, two-column layout ensures a straightforward process for inputting loan details and viewing results.
* **Minimalist Stack:** Built using only **HTML, CSS, and vanilla JavaScript**, requiring no server-side components.
* **Responsive Design:** Styled to look great and function seamlessly on both desktop and mobile devices.

---

## 🚀 Getting Started

Since this is a client-side application, you can run it instantly in any web browser.

### Prerequisites

You only need a modern web browser (like Chrome, Firefox, Safari, or Edge).

### Running Locally

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/YourUsername/emi-calculator.git](https://github.com/YourUsername/emi-calculator.git)
    cd emi-calculator
    ```
    *(Replace `YourUsername/emi-calculator` with the actual path if you've uploaded it.)*
2.  **Open the file:** Locate the `index.html` file in the folder and open it directly with your web browser.

### How to Use

1.  **Loan Amount (₹):** Enter the principal amount you intend to borrow (e.g., `500000`).
2.  **Annual Interest Rate (%):** Enter the yearly interest rate (e.g., `7.5`).
3.  **Loan Tenure (Years):** Enter the duration of the loan (e.g., `5`).
4.  Click the **Calculate EMI** button.

The **Loan Details** section will instantly update, showing your monthly EMI, the total amount you will pay, and the total interest cost.

---

## 📐 The Formula

The calculator uses the standard mathematical formula for EMI:

$$\text{EMI} = \frac{P \times r \times (1 + r)^n}{(1 + r)^n - 1}$$

Where the input variables are converted as follows:
* $P$ = **Principal Loan Amount**
* $r$ = **Monthly Interest Rate** (Annual Rate $\div$ 12 $\div$ 100)
* $n$ = **Loan Tenure in Months** (Years $\times$ 12)

---

## 💻 Tech Stack

| Technology | Role |
| :--- | :--- |
| **HTML5** | Application structure. |
| **CSS3** | Styling, layout, and background gradient design. |
| **Vanilla JavaScript** | Calculation logic and DOM manipulation. |
| **Font Awesome** | Input and result icons ($\text{fa-solid}$). |

---

## 📄 License

This project is open-source and available under the **MIT License**.
