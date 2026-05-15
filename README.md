# FinSecure Bank — New Joiner Request System

## Overview
A ServiceNow project that automates onboarding for new employees:
one request triggers hardware/software provisioning, VPN access,
IT alerts, HR cases, SLAs, and notifications.

## Features
- Global Variable Set for joiner info
- Catalog Items: Laptop + VPN
- Record Producers: IT Alert + HR Case
- Order Guide: bundles all items
- UI Policies & Client Scripts for dynamic behavior
- Flow Designer approvals and task automation
- SLAs for fulfillment tracking
- Notifications for full lifecycle
- Update Set for migration

## Tech Stack
- ServiceNow Platform (PDI)
- Catalog Items, Record Producers
- Flow Designer, IntegrationHub
- SLA Management
- Notifications

## Demo Steps
1. Manager submits “New Joiner Complete Setup” order guide.
2. System creates REQ + 4 RITMs + Incident + HR Case.
3. Approvals trigger SCTASKs for IT and HR teams.
4. SLAs track fulfillment; notifications sent at each stage.
5. Update Set captures all configurations.

## Screenshots
(Add images of Service Portal, Catalog Item form, Flow Designer, SLA dashboard)

## Self-Test Q&A
1. What table does a Record Producer create records on?
2. How many REQ and RITM records are created per submission?
3. What happens to SLA when RITM is Pending?
4. Why use getReference instead of getValue in client script?
5. What gets captured in an update set vs not?

## Author
Sanket Kamble — ServiceNow Developer
