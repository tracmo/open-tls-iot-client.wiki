# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is the **GitHub Wiki repository** for the [open-tls-iot-client](https://github.com/tracmo/open-tls-iot-client) project. It contains documentation only (markdown files and images), not source code.

The main project provides a secure IoT control system using TLS/X.509 certificates over MQTT, consisting of:
- **ESP32 firmware** - IoT device client
- **iOS app** - Mobile controller with Face ID/Touch ID support
- **Lambda function** - IFTTT webhook integration for notifications
- **Test tools** - Device simulators

## Wiki Structure

| File | Content |
|------|---------|
| `Home.md` | Main wiki landing page with navigation |
| `App-User-Instructions.md` | iOS app configuration guide (includes NFC Tag Triggers section) |
| `How-to-create-the-AWS-IoT-device-certificate?.md` | AWS IoT certificate setup |
| `Where-is-AES-key-used-and-how-to-prevent-a-middle-man-attack?.md` | OTP/AES security mechanism |
| `Adding-mobile-notifications.md` | IFTTT + Lambda notification setup |
| `Demo.md` | Video demonstration links |
| `zh/` | Chinese translations |

## Key Technical Concepts

### Security Architecture
- X.509 certificates provide TLS encryption for MQTT communication
- AES-128-ECB encrypted timestamps (`%T` placeholder) prevent replay attacks
- The timestamp structure includes random entropy, UTC epoch, and checksum
- NFC tags use HMAC-SHA256 signed URLs for secure physical triggers (requires NTAG215 or larger)

### Lambda Webhook Build Command
```bash
GOARCH=amd64 GOOS=linux go build -tags lambda.norpc -o bootstrap main.go
zip ifttt_webhook.zip bootstrap
```
Runtime: `provided.al2` (Amazon Linux 2)

## Editing Guidelines

- Wiki pages use GitHub wiki link syntax: `[[Page Name]]`
- Images are stored in `images/` subdirectory
- Keep Chinese translations in `zh/` synchronized with English versions
