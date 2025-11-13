# Testing the Paywall Restore Deadlock Fix

This guide will help you test the fix for GitHub issue #5729 (Paywall Restore Deadlock).

## Prerequisites

### Required
- **macOS** (10.15 Catalina or later)
- **Xcode** (14.0 or later) - Download from Mac App Store
- **Git** - Usually pre-installed on macOS

### Optional but Recommended
- **RevenueCat Account** (free tier works) - https://app.revenuecat.com/signup
- **Apple Developer Account** (free tier works for simulator testing)

---

## Step 1: Install Xcode

1. Open **App Store** on your Mac
2. Search for **"Xcode"**
3. Click **"Get"** or **"Install"** (it's ~15GB, takes 30-60 minutes)
4. Once installed, open Xcode
5. Accept the license agreement
6. Wait for additional components to install

### Verify Installation

Open **Terminal** and run:
```bash
xcode-select --install  # Install command line tools if needed
swift --version          # Should show Swift version 5.x
```

---

## Step 2: Clone the Repository

```bash
# Navigate to your projects folder
cd ~/Documents

# Clone the purchases-ios repository
git clone https://github.com/gonzaloserrano/purchases-ios.git
cd purchases-ios

# Checkout the fix branch
git checkout claude/fix-incomplete-request-011CV68jrcRauTCkgQ6XM99Z

# Verify you're on the right branch
git branch --show-current
```

---

## Step 3: Open the Project in Xcode

```bash
# Open the Xcode project
open RevenueCat.xcodeproj
```

Alternatively:
- Open **Xcode**
- File → Open
- Navigate to `purchases-ios` folder
- Select `RevenueCat.xcodeproj`

---

## Step 4: Set Up a Test App

You need to create a simple test app that uses RevenueCat paywalls. Here's how:

### Option A: Use the Existing Example App

The repository might have example apps. Check:
```bash
ls -la Tests/TestingApps/
ls -la Examples/
```

If there's an example app, open it and skip to Step 5.

### Option B: Create a New Test App

1. In Xcode: **File → New → Project**
2. Choose **"iOS"** → **"App"**
3. Fill in:
   - Product Name: `PaywallDeadlockTest`
   - Team: Your Apple ID (or None for simulator)
   - Organization Identifier: `com.test`
   - Interface: **SwiftUI**
   - Language: **Swift**
4. Save it in a folder outside `purchases-ios`

---

## Step 5: Add RevenueCat SDK to Your Test App

### Using Swift Package Manager (Recommended)

1. In your test app project in Xcode:
   - **File → Add Package Dependencies**
2. Enter the **local path** to purchases-ios:
   ```
   file:///Users/YOUR_USERNAME/Documents/purchases-ios
   ```
   Or use the GitHub URL and specify the branch
3. Click **"Add Package"**
4. Select both:
   - ✅ **RevenueCat**
   - ✅ **RevenueCatUI**
5. Click **"Add Package"**

---

## Step 6: Get RevenueCat API Keys

1. Sign up at https://app.revenuecat.com/signup (free)
2. Create a new app/project
3. Go to **Settings → API Keys**
4. Copy your **Public App Key** (starts with `appl_` or similar)
5. Set up a test product in **Products** section (you can use a fake one for testing)

---

## Step 7: Create the Test Code

Replace the contents of `ContentView.swift` in your test app:

```swift
import SwiftUI
import RevenueCat
import RevenueCatUI

struct ContentView: View {
    @State private var showPaywall = false

    var body: some View {
        VStack(spacing: 20) {
            Text("Paywall Deadlock Test")
                .font(.title)

            Button("Show Paywall (Test Deadlock)") {
                showPaywall = true
            }
            .padding()
            .background(Color.blue)
            .foregroundColor(.white)
            .cornerRadius(10)

            Text("Steps:\n1. Tap button above\n2. On paywall, tap 'Restore'\n3. Watch for freeze (before fix)\n   or smooth operation (after fix)")
                .multilineTextAlignment(.center)
                .padding()
        }
        .sheet(isPresented: $showPaywall) {
            // This presents the paywall without preloading
            // which triggers the deadlock scenario
            PaywallView()
        }
    }
}

@main
struct PaywallDeadlockTestApp: App {
    init() {
        // Configure RevenueCat with your API key
        Purchases.configure(withAPIKey: "YOUR_PUBLIC_API_KEY_HERE")

        // Enable debug logging to see what's happening
        Purchases.logLevel = .debug
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

**Important:** Replace `YOUR_PUBLIC_API_KEY_HERE` with your actual RevenueCat public API key.

---

## Step 8: Build and Run

1. In Xcode, select a simulator (e.g., **iPhone 15**)
   - Click the device dropdown near top-left
   - Choose any iPhone simulator
2. Click the **▶️ Play** button (or press `⌘R`)
3. Wait for the build to complete
4. The simulator will launch with your app

---

## Step 9: Test the Deadlock Fix

### Testing the FIX (Current Branch)

1. In the running app, tap **"Show Paywall"**
2. The paywall should appear
3. Tap the **"Restore"** or **"Restore Purchases"** button
4. **Expected Result:** ✅ The app should remain responsive
   - You might see "Nothing to restore" or similar message
   - The UI should not freeze
   - You can dismiss the paywall

### Testing the BUG (Before Fix)

To see the original deadlock:

```bash
# In Terminal, switch to the commit before the fix
cd ~/Documents/purchases-ios
git log --oneline -5  # Find the commit before yours
git checkout HEAD~1   # Go to previous commit
```

Then:
1. **Clean build** in Xcode: **Product → Clean Build Folder** (⇧⌘K)
2. **Run** the app again (⌘R)
3. Tap "Show Paywall" → "Restore"
4. **Expected Result:** ❌ The app should FREEZE
   - UI becomes unresponsive
   - Spinning beach ball / frozen screen
   - Must force quit the app

Switch back to the fix:
```bash
git checkout claude/fix-incomplete-request-011CV68jrcRauTCkgQ6XM99Z
```

---

## Step 10: Verify in Xcode Debugger

To see the deadlock mechanism in action:

### Before Fix (to see deadlock):
1. Checkout the previous commit (before fix)
2. In Xcode: **Debug → Breakpoints → Create Symbolic Breakpoint**
3. Symbol: `CustomerInfoManager.sendUpdateIfChanged`
4. Run the app with debugger
5. When you tap "Restore", Xcode will pause at the breakpoint
6. Use **Debug → Debug Workflow → View Thread States** to see both threads blocked

### After Fix (to see it working):
1. Checkout the fix branch
2. Set the same breakpoint
3. Step through code and see the lock being released before dispatch

---

## Common Issues & Troubleshooting

### "No such module 'RevenueCat'"
- Make sure you added the package dependency
- Try: **File → Packages → Resolve Package Versions**
- Clean build folder: **Product → Clean Build Folder** (⇧⌘K)

### "Failed to build"
- Check that you're using Xcode 14+
- Make sure iOS deployment target is 13.0+
- Try closing and reopening Xcode

### "Unable to install..."
- You need an Apple Developer account to test on real device
- Use simulator instead (no account needed)

### Paywall doesn't show
- Check your API key is correct
- Check RevenueCat dashboard for errors
- Check Xcode console for error messages

### Can't reproduce deadlock
The deadlock is timing-dependent. Try:
- Testing on a real device (slower than simulator)
- Adding artificial delays
- Testing right after fresh app install

---

## Advanced: Instrumenting the Code

To better understand the fix, add logging:

Edit `CustomerInfoManager.swift` and add print statements:

```swift
private func sendUpdateIfChanged(customerInfo: CustomerInfo) {
    print("🔵 [Thread: \(Thread.current)] Entering sendUpdateIfChanged")

    let notificationData: (observers: [Int: CustomerInfoChangeClosure], previous: CustomerInfo?)? = self.modifyData {
        print("🟢 [Thread: \(Thread.current)] Inside modifyData - LOCK ACQUIRED")
        // ... existing code ...
        print("🟡 [Thread: \(Thread.current)] Exiting modifyData - RELEASING LOCK")
        return (observers: $0.customerInfoObserversByIdentifier, previous: lastSentCustomerInfo)
    }

    print("🟣 [Thread: \(Thread.current)] After modifyData - LOCK RELEASED")

    if let notificationData = notificationData {
        print("🔴 [Thread: \(Thread.current)] Dispatching to main thread WITHOUT lock")
        self.operationDispatcher.dispatchAsyncOnMainThread { [observers = notificationData.observers,
                                                               lastSentCustomerInfo = notificationData.previous] in
            print("⚪️ [Thread: \(Thread.current)] On main thread - notifying observers")
            // ... existing code ...
        }
    }
}
```

Watch the console to see the thread interleaving and lock behavior!

---

## Understanding What You're Testing

**The Deadlock Scenario (Issue #5729):**
- Fresh app install → no cached customer info
- User sees paywall immediately
- User taps "Restore"
- Background thread fetches purchase data
- Main thread tries to read cached data (for display)
- **DEADLOCK** occurs at this exact moment

**The Fix:**
- Background thread releases lock BEFORE dispatching to main thread
- Main thread can now acquire lock when needed
- No circular dependency → No deadlock!

---

## Next Steps After Testing

If the fix works for you:
- Comment on GitHub issue #5729 with your test results
- Test with your production app (if applicable)
- Review the code changes to understand the concurrency pattern

Happy testing! 🚀
