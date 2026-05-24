# Security Specification - Wisdom Announcements

This specification details the cryptographic and role-based access control (RBAC) integrity constraints for the Wisdom Announcements application, adhering to zero-trust principles.

## 1. Data Invariants
* **Admin-Exclusive Structuring**: Only authenticated administrators whose verified email matches `ahmadck200@gmail.com` or who are explicitly registered in the `/admins/` document path are allowed to create/update/delete category titles and announcement feeds.
* **Public Accessibility**: Any viewer (including unauthenticated users) can fetch standard categories and unified announcement feeds.
* **Community Engagement**: Unauthenticated community viewers can increment `likes` on specific posts, and submit new `comments` belonging to specified announcements.
* **Write/Spam Restrictions**: Comments are restricted to 2000 characters. Author names must be <= 100 characters. No anonymous user can edit or delete an announcement, category, or other user's comment.

## 2. The "Dirty Dozen" Payloads (Exploit Vector Scenarios)
The following payloads run a high risk of bypassing validations and must be hard-blocked by security rules:
1. **Payload ID-Poison (Denial of Wallet)**: Injecting 2MB ID string as category ID.
2. **Payload Role-Spoof (Escalation)**: Anonymous user attempt to create a category containing unvalidated admin identifiers.
3. **Payload Ghost-Update (Shadow Field Manipulation)**: User attempts to edit an announcement to change the `type` or append `sponsored: true` tag.
4. **Payload Hijack-Author**: Submitting a comment where `authorName` is spoofed as a system service.
5. **Payload Negative-Likes**: Sending an update to decrement `likes` or set it to `-5`.
6. **Payload Temporal-Attack**: Submitting content with a post-dated or pre-dated `createdAt` timestamp instead of relying on `request.time`.
7. **Payload OutofBounds-Text**: Creating a comment with a 10MB text body.
8. **Payload Orphan-Post**: Posting an announcement referencing a non-existent category ID.
9. **Payload Orphan-Comment**: Submitting a comment referencing an invalid announcement ID.
10. **Payload Status-Shortcut**: Attempting to bypass validations and directly modify the announcement's metadata.
11. **Payload Unsecured-Delete**: Anonymous user attempts to clear an database collection.
12. **Payload Admin-Lockout**: Creating a custom rule that fails to whitelist the developer email `ahmadck200@gmail.com`.

## 3. Recommended Security Configuration & Rules
The following boundaries are defined and secured in `firestore.rules`.
