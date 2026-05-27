# Flowtalk - Documented Bugs & Fixes

This file documents the bugs identified in the application and the changes made to resolve them.

---

## 🐛 Bug 1: Profile Picture Upload and Chat Image Sharing Failure

### Symptoms
*   Users are unable to upload a profile picture on the Profile page.
*   Users are unable to send messages containing images in direct chat conversations.
*   Requests fail silently in the UI or show an internal server error toast notification.

### Root Cause Analysis
*   The backend Express server was initialized with the default body parser:
    ```javascript
    app.use(express.json());
    ```
*   By default, Express restricts the body payload size to **100kb**.
*   Both profile picture updates and chat image uploads read files locally on the client and encode them as base64 Data URLs before sending them within a JSON request body.
*   Because typical image files encoded as base64 string representations easily exceed `100kb`, Express rejected the requests with `PayloadTooLargeError: request entity too large` (HTTP status code `413`) before reaching the route handler or Cloudinary upload controller.

### Solution & Implementation
*   Increased the parser payload limit to `10mb` in `backend/src/index.js` to accommodate larger base64 encoded image strings:
    ```diff
    -app.use(express.json());
    +app.use(express.json({ limit: "10mb" }));
    +app.use(express.urlencoded({ limit: "10mb", extended: true }));
    ```
*   This allows large image payloads to pass successfully to the backend routes, where they are uploaded to Cloudinary.
