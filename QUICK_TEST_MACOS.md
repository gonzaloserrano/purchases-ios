# Quick Test on macOS - 5 Minute Setup

## The Absolute Fastest Way to Test the Fix

### Step 1: Open Terminal on Your Mac

```bash
# Clone this repo to your Mac (if you haven't already)
cd ~/Documents
git clone https://github.com/gonzaloserrano/purchases-ios.git
cd purchases-ios

# Checkout the fix branch
git checkout claude/fix-incomplete-request-011CV68jrcRauTCkgQ6XM99Z
```

### Step 2: Run Unit Tests

The fastest way to verify the fix doesn't break anything:

```bash
# Open the project
open RevenueCat.xcodeproj

# Or if you have xcodebuild, run tests from command line:
xcodebuild test -scheme RevenueCat -destination 'platform=iOS Simulator,name=iPhone 15'
```

In Xcode:
1. Press `⌘U` (Run Tests)
2. Wait for all tests to pass ✅

### Step 3: Create Minimal Paywall Test App

Create a file called `PaywallTest.swift` anywhere on your Mac:

```swift
import SwiftUI
import RevenueCat
import RevenueCatUI

@main
struct PaywallTestApp: App {
    init() {
        // Use demo API key (replace with yours for real testing)
        Purchases.configure(withAPIKey: "appl_demo_key")
        Purchases.logLevel = .debug
    }

    var body: some Scene {
        WindowGroup {
            TestView()
        }
    }
}

struct TestView: View {
    @State private var showPaywall = false

    var body: some View {
        VStack(spacing: 30) {
            Text("🐛 Deadlock Test")
                .font(.largeTitle)

            Text("Before fix: App freezes on restore\nAfter fix: Works smoothly")
                .multilineTextAlignment(.center)
                .foregroundColor(.secondary)

            Button {
                showPaywall = true
            } label: {
                Text("Show Paywall & Test Restore")
                    .padding()
                    .background(Color.blue)
                    .foregroundColor(.white)
                    .cornerRadius(10)
            }
        }
        .padding()
        .sheet(isPresented: $showPaywall) {
            PaywallView()
        }
    }
}
```

Then create a new iOS app in Xcode:
1. File → New → Project → iOS App
2. Copy the code above into `ContentView.swift`
3. Add RevenueCat package dependency (local path to this repo)
4. Run and test!

### Step 4: Visual Test

#### Test WITH the fix (current branch):
1. Run the app
2. Tap "Show Paywall & Test Restore"
3. On the paywall, tap "Restore Purchases"
4. **Expected: App stays responsive** ✅

#### Test WITHOUT the fix (see the bug):
```bash
# In Terminal
cd ~/Documents/purchases-ios
git checkout HEAD~1  # Go to commit before the fix
```

Then:
1. Clean build in Xcode: `⌘⇧K`
2. Run again: `⌘R`
3. Tap "Show Paywall & Test Restore"
4. **Expected: App FREEZES** ❌ (This is the bug!)

```bash
# Switch back to the fix
git checkout claude/fix-incomplete-request-011CV68jrcRauTCkgQ6XM99Z
```

---

## Even Simpler: Just Read the Code

If you just want to understand the fix without running anything:

### Look at the diff:
```bash
cd ~/Documents/purchases-ios
git show HEAD
```

### Key change:
**Before** (causes deadlock):
```swift
self.modifyData {
    // ... update state ...
    self.dispatchAsyncOnMainThread { ... }  // ⚠️ Dispatch while holding lock
}
```

**After** (fixed):
```swift
let data = self.modifyData {
    // ... update state ...
    return capturedData  // Return data to use outside lock
}  // ✅ Lock released here

// Now dispatch WITHOUT holding the lock
if let data = data {
    self.dispatchAsyncOnMainThread { ... }  // ✅ Safe!
}
```

---

## Verify Without Running

You can also just verify the logic by inspecting the code:

```bash
cd ~/Documents/purchases-ios

# View the fix
git show HEAD:Sources/Identity/CustomerInfoManager.swift | grep -A 30 "sendUpdateIfChanged"

# View before fix
git show HEAD~1:Sources/Identity/CustomerInfoManager.swift | grep -A 30 "sendUpdateIfChanged"
```

Compare the two and you'll see:
- **Before**: `dispatchAsyncOnMainThread` is called INSIDE `modifyData { }` block
- **After**: `dispatchAsyncOnMainThread` is called OUTSIDE, after lock is released

That's the entire fix! 🎯

---

## Need Help?

- **Xcode not installed?** Download from Mac App Store (it's free but large, ~15GB)
- **Don't want to install Xcode?** Just review the code diff with `git show HEAD`
- **Want to see tests?** Run `open RevenueCat.xcodeproj` then press `⌘U`

The detailed guide is in `TESTING_DEADLOCK_FIX.md` if you want more comprehensive testing.
