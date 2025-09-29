# 💰 EMI Calculator

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

A clean, responsive, single-page application built with vanilla JavaScript, HTML, and CSS to calculate the **Equal Monthly Installment (EMI)** for any loan.

## ✨ Features

* **Standard EMI Calculation:** Accurately computes EMI, Total Interest Payable, and Total Payment based on the principal amount, annual interest rate, and loan tenure.
* **Intuitive Interface:** A simple, side-by-side layout for inputs and results, providing a clear user experience.
* **Minimalist Stack:** Built using only client-side technologies (HTML, CSS, JavaScript) with no external frameworks.
* **Modern Design:** Utilizes CSS gradients and shadows for a contemporary, clean look.

---

## 🚀 Getting Started

Since this is a client-side application, running it is straightforward.

### Prerequisites

You need a modern web browser (Chrome, Firefox, Safari, Edge).

### Installation & Execution

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/NSaiHanuman/EMI-Calculator.git](https://github.com/NSaiHanuman/EMI-Calculator.git)
    cd EMI-Calculator
    ```
2.  **Open the file:** Open the `index.html` file directly in your web browser.

### How to Use

1.  **Enter Loan Amount (Principal):** The total amount borrowed (e.g., `1000000`).
2.  **Enter Annual Interest Rate (%):** The yearly rate offered by the lender (e.g., `8.5`).
3.  **Enter Loan Tenure (Years):** The duration of the loan (e.g., `20`).
4.  Click the **Calculate EMI** button.

The results will instantly appear, displaying the monthly EMI, the total amount you will pay over the loan period, and the total interest accrued.

---

## 🛠️ Calculation Logic

The calculator implements the standard EMI formula:

$$\text{EMI} = \frac{P \times r \times (1 + r)^n}{(1 + r)^n - 1}$$

Where:
* $P$ = Principal Loan Amount
* $r$ = Monthly Interest Rate (Annual Rate / 12 / 100)
* $n$ = Loan Tenure in Months (Years $\times$ 12)

The JavaScript converts the annual rate and tenure in years into their monthly equivalents before performing the calculation using `Math.pow()`.

---

## 💻 Tech Stack

* **HTML5:** Structure and Semantics.
* **CSS3:** Styling and Layout (Flexbox & custom gradient background).
* **Vanilla JavaScript (ES6+):** All calculation and DOM manipulation logic.
* **Font Awesome:** Used for input and result icons.

---

## 📄 License

This project is licensed under the **MIT License**.
