# 🍕 Eat-N-Split

An intuitive bill-splitting application built using **React.js**. This application helps users track shared expenses, add friends, and calculate balances automatically (who owes whom and how much).

Developed as part of **Jonas Schmedtmann's The Ultimate React Course**, this project showcases fundamental React patterns including state lifting, controlled components, and complex conditional rendering.

---

## 🚀 Live Demo

[View Live App](https://Yasir-Maken.github.io/eat-n-split)

---

## 📸 Screenshots

### 1. Main Dashboard

View list of friends with clear visual indicators of balance states (red for debt, green for credit, grey for even).
![Main Dashboard](./public/1-first-page.png)

### 2. Add New Friend Form

Dynamically expand the form to add new friends with custom avatar images using controlled inputs.
![Add Friend Form](./public/2-add-friend.png)

### 3. Split the Bill Component

Select a friend to open the bill calculation interface. Automated balance recalculations happen instantly based on who paid the initial bill.
![Split Bill Form](./public/3-split-the-bill-form.png)

---

## ✨ Features

- **Friend Management:** Add new friends with custom names and avatars.
- **Dynamic Selection:** Toggle selection to target a specific friend for bill splitting.
- **Automated Expense Calculation:** Automatically computes your friend's share based on total bill value and your individual expense.
- **Payer Toggle:** State-driven determination of who paid the bill (You vs. Friend) to adjust balances accurately.
- **Interactive UI Feedback:** Color-coded status updates (Red/Green/Grey) indicating overall balance status per contact.

---

## 🧠 Key Learnings & Engineering Concepts Demonstrated

Through building this application, I strengthened my mastery of core React principles:

1. **Lifting State Up:** Managed application state at parent levels to keep the friend list, active selection state, and balance calculations in sync across sibling components.
2. **Controlled Components:** Handled form inputs (`input`, `select`) strictly through React `useState` hooks to ensure single sources of truth.
3. **Derived State:** Calculated friend expenses and remaining balances on the fly directly from state rather than keeping unnecessary duplicate state variables.
4. **Conditional Rendering:** Rendered dynamic UI elements conditionally (e.g., toggling the "Add Friend" form, switching buttons between "Select" and "Close", showing the "Split Bill" panel only when a friend is active).
5. **Immutable State Updates:** Safely mutated complex array and object states using `map` and spread syntax (`...`) to preserve React's reactivity paradigms.

---

## 🛠️ Built With

- **React.js** (Create React App)
- **JavaScript (ES6+)**
- **CSS3** (Custom styling & layout)

---

## ⚙️ Getting Started Locally

To run this application locally on your machine:

1. **Clone the repository:**
   ````bash
   git clone https://github.com/Yasir-Maken/eat-n-split.git
   cd eat-n-split
   npm install
   npm start```
   ````
