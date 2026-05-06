# expo-app-template

Config-only template for new Expo apps. The base app is always generated fresh from Expo's official template — this repo just holds the EAS + CI config that never changes.

---

## One-time machine setup

Only needed the first time on a new machine.

```bash
# Install EAS CLI
npm install -g eas-cli

# Log in to your Expo account (create one free at expo.dev if needed)
eas login
```

---

## Starting a new app

### 1. Scaffold the app

```bash
npx create-expo-app@latest my-app-name --template default
cd my-app-name
```

### 2. Copy in the config files from this repo

```bash
# From inside your new app directory:
cp /path/to/this/repo/eas.json .
cp -r /path/to/this/repo/.github .
```

Or just copy them manually — there are only 2 files.

### 3. Register the app with EAS

```bash
eas init
```

This writes a unique `projectId` into `app.json`. Each app needs its own.

### 4. Update app identity in `app.json`

Change these fields to match your new app:

```json
{
  "expo": {
    "name": "My App Name",
    "slug": "my-app-name",
    "ios": {
      "bundleIdentifier": "com.yourname.myappname"
    },
    "android": {
      "package": "com.yourname.myappname"
    }
  }
}
```

### 5. Push to a new GitHub repo

```bash
git init
git add .
git commit -m "init"
git remote add origin https://github.com/yourusername/my-app-name.git
git push -u origin main
```

### 6. Add EXPO_TOKEN to GitHub Actions secrets

1. Go to expo.dev → Account Settings → Access Tokens → create a token
2. In your GitHub repo: Settings → Secrets and variables → Actions → New secret
3. Name: `EXPO_TOKEN`, Value: the token you just created

### 7. Verify CI works

Push any small change to `main`. The `EAS Update` workflow should appear in the Actions tab and complete in ~2 minutes.

---

## How updates work

Every push to `main`:
- GitHub Actions bundles your JS and pushes it to Expo's CDN via `eas update --auto`
- Users with your app installed get the new JS bundle silently on next launch
- No App Store review, no new build needed

This only updates JS/assets. If you add a native module (anything with `android/` or `ios/` in its package), you need a new `eas build`.

---

## EAS build profiles (in `eas.json`)

| Profile | Use for |
|---|---|
| `development` | Local testing with `expo-dev-client` |
| `preview` | Sharing builds internally (no store needed) |
| `production` | App Store / Play Store submissions |

```bash
eas build --platform ios --profile production
eas build --platform android --profile production
```

Free tier: 15 iOS + 15 Android builds/month.
