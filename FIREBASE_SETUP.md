# Monadar Henshel Firebase Setup

1. Create a Firebase project.
2. Enable Authentication with Email/Password.
3. Create the admin user in Firebase Authentication. Keep that email and password only in Firebase/your password manager.
4. Create Firestore Database.
5. Paste your web app config into `firebase-config.js`.

Collections used:

- `products`
- `productClicks`

Deploy the repository's `firestore.rules` file with Firebase CLI:

```bash
firebase deploy --project monadar-henshel --only firestore:rules
```

Before signing in to the admin page, assign the authenticated admin user's custom claim:

```bash
# In a trusted environment with Firebase Admin SDK initialized:
import { getAuth } from "firebase-admin/auth";

await getAuth().setCustomUserClaims("USER_UID", { admin: true });
```

After setting or changing an admin claim, sign out and sign in again (or force-refresh the ID token) so `admin == true` is present in the token.

Until Firebase config is added, the public menu can use local browser storage, but admin login is disabled. This keeps admin credentials out of the public GitHub Pages code.

Security notes:

- Never commit the admin password to this repository.
- Use a strong Firebase Authentication password and rotate it if it was ever shared.
- Only accounts with the `admin: true` custom claim may create, update, or delete products.
- Product click writes are limited to incrementing the existing count by one; direct replacement or deletion is not allowed for anonymous users.
