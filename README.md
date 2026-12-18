# Toggle Browser

A simple macOS app to toggle between Chrome and Brave as the default browser.

## Features

- 🔄 Toggle between Chrome and Brave with a single command
- 🌐 Works with HTML files and links
- ⚡ Changes all relevant system handlers (HTTP, HTTPS, LaunchServices)
- 🎯 Available from Terminal, Spotlight, or direct execution

## Requirements

### Dependencies

1. **Homebrew** - Package manager for macOS
   - Install: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

2. **duti** - Utility to set default apps/handlers
   - Install: `brew install duti`

3. **macOS** - Tested on macOS 13+

## Installation

### Option 1: Use the included app

```bash
# Copy to Applications folder
cp -r Toggle\ Browser.app /Applications/

# Or copy from GitHub
cp -r ~/Github/toggle-browser/Toggle\ Browser.app /Applications/
```

### Option 2: Clone and install

```bash
cd ~/Github
git clone <repository-url> toggle-browser
cp -r toggle-browser/Toggle\ Browser.app /Applications/
```

## Usage

### Method 1: From Terminal

```bash
/Applications/Toggle\ Browser.app/Contents/MacOS/Toggle\ Browser
```

### Method 2: From Spotlight

1. Press **Cmd+Space**
2. Type: `Toggle Browser`
3. Press **Enter**

### Method 3: Direct execution

```bash
open /Applications/Toggle\ Browser.app
```

## Creating an Apple Shortcut

To create a convenient Shortcut in Apple's Shortcuts app:

### Step 1: Open Shortcuts app

```bash
open /System/Applications/Shortcuts.app
```

Or search for "Shortcuts" in Spotlight (Cmd+Space)

### Step 2: Create new shortcut

- Click **+ Create Shortcut**
- Search for: **"Run Shell Script"**
- Click to add it to your shortcut

### Step 3: Add the command

Paste this command in the shell script field:

```bash
/Applications/Toggle\ Browser.app/Contents/MacOS/Toggle\ Browser
```

### Step 4: (Optional) Add display output

- Search for: **"Show Result"**
- Add it after the shell script to see the confirmation

### Step 5: Save the shortcut

- Click **Done** (or Cmd+S)
- Name it: **"Toggle Browser"**
- Click **Done** to save

### Step 6: Run from Spotlight

Now you can:
- Press **Cmd+Space**
- Type: **"Toggle Browser"**
- Press **Enter**

## How it works

The app uses `duti` to change these system handlers:

- `com.apple.LaunchServices.useOpenPanel` - Default browser handler
- `http://` - HTTP scheme handler
- `https://` - HTTPS scheme handler

Each execution detects the current browser and toggles to the other one:
- Chrome → Brave
- Brave → Chrome

## Verification

To verify which browser is currently set:

```bash
/opt/homebrew/bin/duti -d com.apple.LaunchServices.useOpenPanel
```

Output will be either:
- `com.google.Chrome` (Chrome is default)
- `com.brave.Browser` (Brave is default)

## Troubleshooting

### "duti: command not found"

```bash
brew install duti
```

### "Toggle Browser not found in Spotlight"

Restart Spotlight indexing:

```bash
killall mds
```

### Browser didn't change

Verify the installation:

```bash
ls -la /Applications/Toggle\ Browser.app/Contents/MacOS/
```

Should show: `Toggle Browser` file (executable)

## Repository

https://github.com/cotarelo/toggle-browser

## License

Personal project
