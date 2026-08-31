# Bill Buddy

Bill Buddy is a multi-platform application designed to help households track utility bill due dates and payments in one central hub[cite: 1]. It features a dedicated **Admin Portal** for utility companies (electricity, water, internet) and government agencies to issue official monthly statements, update billing information, and verify submitted payments[cite: 1].

## Key Features

* **Bill Tracking & Monitoring** – View all household utility bills (electricity, water, internet, government), check due dates, and track real-time payment statuses (Paid/Unpaid)[cite: 1].
* **Admin Provider Portal** – Dashboard for utility providers and government representatives to issue monthly bills, bulk-import customer accounts, and update tariff schedules[cite: 1].
* **Direct Payments & Receipt Upload** – Pay directly through integrated online payment gateways (e.g., GCash, Maya, Bank Transfer) or upload receipt photos as proof of payment for record-keeping[cite: 1].
* **Automated Receipt Verification** – Verification pipeline where admins review and approve uploaded receipts before switching bill status from "Pending" to "Paid".
* **Reminders & Push Notifications** – Receive automated alerts and notifications prior to due dates[cite: 1].
* **Household Multi-User Sharing** – Invite housemates or family members to a shared household account to manage expenses and avoid duplicate payments.
* **Reports & Consumption Analytics** – Track monthly utility expenditure trends, view usage analytics, and export or print summary reports[cite: 1].

---

## User Roles & Access Levels

| Role | Device / Platform | Key Responsibilities |
|------|-------------------|----------------------|
| **User / Household Member** | Mobile App | Views bills, pays online, uploads payment receipts, and monitors household expenses[cite: 1]. |
| **Admin (Government / Utility Provider)** | Web Dashboard / Laptop | Issues/bulk-uploads official bills, sets tariffs, manages subscribers, and verifies payment receipts[cite: 1]. |

---

## App Flow & Screens

Based on the original wireframes and expanded admin workflows[cite: 1]:

1. **Get Started** – Welcome screen and app introduction[cite: 1].
2. **Auth Switcher** – Gateway screen to choose **User Login** or **Admin/Provider Portal**.
3. **Login / Sign Up** – Login (Username/Password)[cite: 1] and Sign Up screens (Full Name, Email, Username, Password)[cite: 1] for both Users and Utility Admins.
4. **User Dashboard** – Overview screen displaying bill counters (Upcoming Bills, Paid Bills, Unpaid Bills)[cite: 1].
5. **Admin Dashboard** – Overview screen displaying total issued bills, pending receipt verifications, and active subscriber profiles.
6. **Admin Utility Management** – Interface to generate new bills or bulk-upload monthly billing files (CSV/Excel).
7. **Add Bill** – Manual bill entry screen (Bill Type, Amount, Due Date, Status)[cite: 1].
8. **Bill List** – Summary list of active bills (Electricity, Water, Internet) with amounts, due dates, and payment statuses[cite: 1].
9. **Pay Bill & Payment Options** – Direct online payment gateway selection[cite: 1].
10. **Confirm Payment & Receipt Upload** – Payment confirmation details (Bill Type, Amount, Due Date)[cite: 1] and receipt attachment upload.
11. **Admin Verification Screen** – Provider review portal to approve or reject uploaded receipts.
12. **Reports** – Financial summary showing Total Bills, Paid Bills, Unpaid Bills, usage trends, and a "Print Report" action button[cite: 1].
13. **Log Out** – Exit confirmation modal ("Are you sure you want to log out? Yes/No")[cite: 1].

---

## Roadmap

- [ ] Finalize tech stack (Mobile app framework for Users + Web panel for Admin Providers)[cite: 1]
- [ ] Build UI screens from wireframes for both Mobile and Web platforms[cite: 1]
- [ ] Implement multi-role authentication (User Login, Admin Login, Sign Up)[cite: 1]
- [ ] Develop Admin Provider Portal (Bill generation, bulk file import, receipt verification workflow)
- [ ] Implement mobile user bill management features (Add, View, List, Filter)[cite: 1]
- [ ] Integrate online payment options and receipt upload pipeline[cite: 1]
- [ ] Implement push notification engine for payment reminders[cite: 1]
- [ ] Build analytics engine, consumption charts, and report printing/export features[cite: 1]

---

## Team

> Aira J. Segovia

> Zyrenne P. Lucero

```