# Privacy Policy

**Updated:** 2026-12-17

## Overview

BoxFit 3D is a self-hosted tool for choosing packaging and checking compliance with the EU PPWR regulation. It runs on the operator's own server or computer. It does not use advertising, third-party analytics, tracking, or session recording, and it does not send data to third parties.

## Data processed

- **Catalog:** Products, cartons, and carrier tariffs entered by the operator are stored in the operator's PostgreSQL database.
- **Packing records:** Packed shipments, Article 24 exceptions, and carton procurement requests are stored in the same database so they can be presented in a market surveillance audit.
- **Uploaded order files:** CSV files uploaded for a fleet audit are processed in server memory and are not stored.
- **Accounts:** When authentication is enabled, user accounts store an email address, a role, and a salted scrypt password hash. Sessions use an `HttpOnly` cookie that is not used for tracking.
- **Browser storage:** The selected light or dark theme and the IDs of Article 24 exceptions logged at that pack station are kept in the browser's local storage and never leave the device.
- **Server logs:** Access logs (IP address, time, path) may exist depending on the environment the operator deploys the app in.

## Network access

All assets, including the font and the QR code library, are served from the same origin. The handheld scanner uses the phone camera only after the browser grants permission, and processes images on the device.

## Deleting data

Local browser data can be removed by clearing site data in the browser. Server-side data is controlled by the organization that deploys BoxFit 3D, and requests for access or deletion should be sent to that organization.

## Contact

Dimitrije Jović ([GitHub](https://github.com/DimitrijeJovic))
