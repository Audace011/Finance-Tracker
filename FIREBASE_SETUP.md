# Firebase Setup Instructions

## Migration Complete! ✅

Your application has been successfully migrated from Supabase to Firebase.

## What Was Changed

1. ✅ Authentication: Now using Firebase Authentication (Email/Password + Google Sign-In)
2. ✅ Database: Now using Firestore instead of Supabase PostgreSQL
3. ✅ All data operations updated to use Firestore
4. ✅ Supabase dependencies removed

## Required Firebase Console Setup

### 1. Firestore Security Rules

Go to Firebase Console → Firestore Database → Rules and add these security rules:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Helper function to check if user is authenticated
    function isAuthenticated() {
      return request.auth != null;
    }
    
    // Helper function to check if user owns the resource
    function isOwner(userId) {
      return isAuthenticated() && request.auth.uid == userId;
    }
    
    // Profiles collection - users can only access their own profile
    match /profiles/{userId} {
      allow read, write: if isOwner(userId);
    }
    
    // Categories collection - users can only access their own categories
    match /categories/{categoryId} {
      allow read, write: if isAuthenticated() && resource.data.user_id == request.auth.uid;
      allow create: if isAuthenticated() && request.resource.data.user_id == request.auth.uid;
    }
    
    // Transactions collection - users can only access their own transactions
    match /transactions/{transactionId} {
      allow read, write: if isAuthenticated() && resource.data.user_id == request.auth.uid;
      allow create: if isAuthenticated() && request.resource.data.user_id == request.auth.uid;
    }
  }
}
```

### 2. Firestore Indexes

Firestore may require composite indexes for some queries. If you see an error message about missing indexes, click the link in the error to create them automatically, or manually create:

**For Transactions:**
- Collection: `transactions`
- Fields: `user_id` (Ascending), `date` (Descending)

**For Categories:**
- Collection: `categories`
- Fields: `user_id` (Ascending), `name` (Ascending)

### 3. Authentication Providers

Make sure these are enabled in Firebase Console → Authentication → Sign-in method:
- ✅ Email/Password
- ✅ Google

## Environment Variables (Optional)

If you want to use environment variables instead of hardcoded values, create a `.env` file:

```
VITE_FIREBASE_API_KEY=AIzaSyDynRZcAvctohFXjabLVdjwLlkS0iQQ1QA
VITE_FIREBASE_AUTH_DOMAIN=finance-tracker-3c9ae.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=finance-tracker-3c9ae
VITE_FIREBASE_STORAGE_BUCKET=finance-tracker-3c9ae.firebasestorage.app
VITE_FIREBASE_MESSAGING_SENDER_ID=878454465580
VITE_FIREBASE_APP_ID=1:878454465580:web:78a1ac15c7e35e86639d89
VITE_FIREBASE_MEASUREMENT_ID=G-9GZQTWG3MB
```

The config file already has fallback values, so this is optional.

## Testing

1. Start the development server: `npm run dev`
2. Try signing up with email/password
3. Try signing in with Google
4. Create categories and transactions
5. Verify all data operations work correctly

## Notes

- User IDs are now Firebase UIDs (different format from Supabase UUIDs)
- All existing Supabase data is not migrated (fresh start as requested)
- Firestore uses a NoSQL document structure
- Category joins in transactions are handled by fetching category data separately

## Troubleshooting

If you encounter index errors:
1. Check the browser console for the exact error
2. Click the link in the error message to create the index automatically
3. Or manually create indexes in Firebase Console → Firestore → Indexes

If authentication doesn't work:
1. Verify Email/Password and Google providers are enabled
2. Check that your Firebase project is active
3. Verify the credentials in `src/integrations/firebase/config.ts`

