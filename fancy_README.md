# 🚀 Procure-to-Pay (P2P) Process in SAP MM  

<p align="center">
  <img src="https://img.shields.io/badge/SAP-MM-blue?style=for-the-badge&logo=sap" />
  <img src="https://img.shields.io/badge/Module-FI-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Module-SD-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/System-SAP%20ECC%20%7C%20S%2F4HANA-red?style=for-the-badge" />
</p>

<p align="center">
  <b>End-to-End Procurement Automation using SAP ERP</b>
</p>

---

## 📌 Overview  
This project demonstrates the Procure-to-Pay (P2P) Cycle in SAP, covering the complete lifecycle from purchase request to vendor payment.

---

## 👨‍💻 Author  
**Abhigyan Kumar Tiwari**  
Roll No.: 23053512  
SAP BTP | B.Tech CSE  

---

## 🧩 Tech Stack  
- SAP MM  
- SAP FI  
- SAP SD  
- SAP GUI  
- SAP BTP  

---

## 🔄 P2P Process Flow  

```mermaid
flowchart LR
    A[Purchase Requisition (ME51N)] --> B[RFQ (ME41)]
    B --> C[Purchase Order (ME21N)]
    C --> D[Goods Receipt (MIGO)]
    D --> E[Invoice Verification (MIRO)]
    E --> F[Payment Run (F110)]
```

---

## ⚙️ Key Features  
- Three-Way Matching  
- Document Linkage  
- Approval Workflow  
- Real-time Financial Integration  

---

## 🚧 Problems Solved  
- Manual delays  
- Lack of visibility  
- Invoice errors  
- Late payments  

---

## 📊 Workflow Summary  

| Step | T-Code | Description |
|------|--------|------------|
| 1 | ME51N | Purchase Requisition |
| 2 | ME41 | RFQ |
| 3 | ME21N | Purchase Order |
| 4 | MIGO | Goods Receipt |
| 5 | MIRO | Invoice Verification |
| 6 | F110 | Payment Run |

---

## 🚀 Future Enhancements  
- SAP S/4HANA  
- SAP Ariba  
- AI Automation  
- SAP Fiori  

---

## ⭐ Conclusion  
SAP P2P automates procurement into a structured and efficient workflow.

