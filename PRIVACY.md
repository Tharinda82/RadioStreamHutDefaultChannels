# Privacy Policy for Radio Stream Hut

**Last Updated:** January 8, 2026  
**Version:** 1.0.0

## Introduction

Radio Stream Hut ("we", "our", or "the app") is committed to protecting your privacy. This Privacy Policy explains how the app handles information when you use our radio streaming application.

## Information Collection and Use

### Data We DO NOT Collect

Radio Stream Hut is designed with privacy in mind. We **DO NOT**:

- Collect any personally identifiable information (PII)
- Track your location
- Access your contacts
- Monitor your browsing history
- Collect analytics or usage statistics
- Share any data with third parties
- Require user registration or accounts
- Use advertising trackers
- Store data on remote servers

### Data Stored Locally on Your Device

All data in Radio Stream Hut is stored **locally on your device only** and never leaves your device. This includes:

#### 1. **Channel Information**
- Channel names you create or add
- Streaming URLs for radio stations
- Channel images (if you choose to add them)
- Channel order/arrangement preferences

**Storage Method:** Hive local database  
**Purpose:** To save your custom radio channels for playback

#### 2. **Data Usage Statistics** (Android Only)
- Network data consumption for streaming
- Cumulative data usage tracking for the app

**Storage Method:** Local Hive database  
**Purpose:** To help you monitor your data consumption  
**Note:** This data is stored locally and can be reset at any time

#### 3. **Playback State**
- Current playing channel
- Volume preferences
- Player state (playing/paused)

**Storage Method:** App memory (temporary)  
**Purpose:** To maintain playback continuity during app use

## Permissions

The app requires the following permissions:

### Android Permissions

1. **INTERNET** - Required to stream radio content from online sources
2. **WAKE_LOCK** - Keeps the device awake during audio playback
3. **FOREGROUND_SERVICE** - Enables background audio playback
4. **FOREGROUND_SERVICE_MEDIA_PLAYBACK** - Specifically for media playback in the background

### iOS Permissions

1. **Network Access** - Required to stream radio content
2. **Background Audio** - Enables audio playback when the app is in the background

### Optional Permissions

1. **Photo Library/Storage Access** - Only requested when you choose to add a custom image for a channel. This permission is never used without your explicit action.
2. **File System Access** - Only requested when you choose to export or import channel configurations

**Important:** All permissions are used solely for their stated purposes and do not enable any data collection or transmission to external servers.

## Third-Party Services

### Audio Streaming

The app connects to third-party radio streaming URLs that **you provide**. We do not control these third-party services or their privacy practices. When you stream content:

- Your device connects directly to the streaming service
- The streaming provider may see your IP address and streaming activity
- We recommend reviewing the privacy policies of the radio stations you choose to stream

### Default Channels Feature

If you choose to load "Default Channels" in the Settings page, the app fetches a JSON file from:
```
https://raw.githubusercontent.com/Tharinda82/RadioStreamHutDefaultChannels/main/default_SL_channels.json
```

This is a **one-time fetch** when you tap the button. No personal data is transmitted - only a standard HTTP GET request to retrieve the channel list.