# 🛠️ Test Environment & Setup Guide

This document explains how to set up and access the QA/Test environment for manual testing and automation runs.

---

## 🌐 Environment URLs

| Environment | URL |
|-------------|-----|
| QA | https://qa.myapp.com |
| UAT | https://uat.myapp.com |
| Staging | https://staging.myapp.com |
| Production | https://www.myapp.com |

---

## 🔐 Test Credentials

> *Note: Use dummy accounts only. Do not use real customer data.*

| Role | Username | Password |
|------|----------|----------|
| Admin | `admin.qa@myapp.com` | `Adm!nQ@123` |
| User | `user.qa@myapp.com` | `User!@#456` |
| Guest | `guest@myapp.com` | `Gue$t789` |

---

## 🧪 Services to Test

| Feature | Endpoint | Notes |
|--------|----------|-------|
| Login | `/api/auth/login` | Check rate limiting & error handling |
| Product Search | `/api/products/search` | Check
