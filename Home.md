# 🏢 BNI MemberLists Scraping

## 📌 Overview

This module automates the process of extracting **BNI (Business Network International) chapter member details** from official chapter websites. It ensures accurate collection of structured data such as **name, designation, company, phone number, and email** for networking and analytics purposes.

---

## ⚙️ Key Features

* **Automated Extraction** → Scrapes member details from multiple BNI chapter URLs.
* **Structured Output** → Stores data in a clean tabular format for easy access and export.
* **Multi-Chapter Support** → Handles multiple district/state-level BNI websites dynamically.
* **Scalable** → Easily extendable to new chapters or regions.

---

## 🔄 Workflow

1. **Input** chapter URLs (manually or via admin dashboard).
2. **Scraper navigates** through the member list pages (handles pagination if available).
3. **Extracted data** includes:

   * Member Name
   * Designation
   * Company/Organization
   * Contact Information (Phone, Email)
   * Chapter Name
4. **Data stored** in Firestore (or CSV/Excel export via admin dashboard).
5. **Users can filter** by country → state → district → chapter in the frontend dashboard.

---

## 📸 Sample Output Screenshots

Here are some snapshots from the scraping results:
![WhatsApp Image 2025-09-09 at 22 21 50_a6b23060](https://github.com/user-attachments/assets/50124048-4402-4015-81a6-f275af3b167a)
![WhatsApp Image 2025-09-09 at 22 22 26_e09b027c](https://github.com/user-attachments/assets/57ef7c71-f101-42e2-87cd-7585dd925e25)
![WhatsApp Image 2025-09-09 at 22 22 27_bef03627](https://github.com/user-attachments/assets/2d19a403-4b24-4a65-8436-5fcf08f7bb31)
![WhatsApp Image 2025-09-09 at 22 22 27_b73cd9ca](https://github.com/user-attachments/assets/bedd07ff-67a5-4543-b0ff-fd4a4f68b346)
![WhatsApp Image 2025-09-09 at 22 22 28_eec0cffc](https://github.com/user-attachments/assets/9a0fef2a-e4c8-4b91-81c9-fc829c6fdee1)
![WhatsApp Image 2025-09-09 at 22 22 28_dc22a262](https://github.com/user-attachments/assets/71124b0a-0f5d-4665-898f-25cdae54c493)
![WhatsApp Image 2025-09-09 at 22 22 29_b345b689](https://github.com/user-attachments/assets/f086338c-fcd0-4535-9e8e-9531ca793b0e)
![WhatsApp Image 2025-09-09 at 22 22 29_ec69a496](https://github.com/user-attachments/assets/f12e8a33-3ddd-4a75-a6c8-1eeca644895a)

---




## 🚀 Tech Stack

* **Node.js + Puppeteer** → Web scraping automation
* **Firebase Firestore** → Data storage
* **Bootstrap/Tailwind** → Dashboard UI
* **CSV/Excel Export** → Data portability

---

## ✅ Use Cases

* Building a **networking contact directory**.
* Chapter-wise **business intelligence**.
* Assisting **BNI members** with visibility across regions.
