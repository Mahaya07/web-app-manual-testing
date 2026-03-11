# Test Plan — Demoblaze E-Commerce Web Application

**Prepared By:** Mahaya Zeb Khan  
**Date:** 09 March 2026  
**Application:** Demoblaze (www.demoblaze.com)  
**Version:** 1.0  

---

## 1. Objective
To validate the functional quality of Demoblaze e-commerce 
web application by testing core user journeys, UI behaviour, 
and business workflows end-to-end.

---

## 2. Scope — What We Will Test

| Module | Features |
|--------|---------|
| Home Page | Page load, categories, navigation |
| Categories | Phones, Laptops, Monitors selection |
| Product Page | Product details, price, Add to Cart |
| Cart | Add/remove items, price display |
| Checkout | Form validation, order placement |
| Login/Register | Valid, invalid, empty field scenarios |
| Contact Form | Form submission and validation |

---

## 3. Out of Scope — What We Will NOT Test
- Payment gateway (no real transactions)
- Backend database directly
- Performance/load testing
- Security penetration testing

---

## 4. Test Types
- Functional Testing
- UI/UX Testing
- Negative Testing
- Boundary Value Testing
- Cross-browser Testing (Chrome + Firefox)
- Exploratory Testing

---

## 5. Entry Criteria (When do we START testing?)
- Application is accessible on www.demoblaze.com
- All modules are visible and loadable
- Test cases are written and reviewed

---

## 6. Exit Criteria (When do we STOP testing?)
- All planned test cases executed
- All critical and high bugs reported
- Pass rate of minimum 80% achieved
- Test summary report completed

---

## 7. Test Environment
- Browser: Google Chrome (latest)
- Secondary Browser: Mozilla Firefox
- OS: Windows
- Device: Desktop

---

## 8. Risks
| Risk | Impact | Mitigation |
|------|--------|------------|
| Demo site may be unstable | High | Test during off-peak hours |
| No access to backend | Medium | Focus on UI validation |
| Limited test data | Low | Use multiple test accounts |

---

## 9. Exploratory Testing Findings (Pre-Test Observations)
During initial exploration the following issues were noted:

1. **Currency symbol missing in cart** — Products show $ 
   on product page but $ symbol missing in cart view
2. **Category highlight missing** — Selected category 
   does not show active/highlighted state

---

## 10. Deliverables
- [ ] Test Plan (this document)
- [ ] Test Cases (25+ scenarios)
- [ ] Bug Reports (all defects found)
- [ ] Screenshots (evidence for all tests)
- [ ] Test Summary Report (final results)

---

## 11. Timeline
| Activity | Duration |
|----------|---------|
| Test Planning | Day 1 |
| Test Case Writing | Day 1-2 |
| Test Execution | Day 2-3 |
| Bug Reporting | Day 2-3 |
| Test Summary | Day 3 |
```