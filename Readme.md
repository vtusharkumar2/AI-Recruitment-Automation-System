# Installation Request Automation using n8n

## Overview
Built an event-driven automation workflow using n8n to streamline installation requests and prioritize urgent bookings.

## Problem
Manual tracking of installation requests can delay urgent appointments and slow down response time.

## Solution
Created an automated workflow that:

- Captures installation requests via form trigger
- Validates preferred install date
- Detects urgent requests within 7 days
- Sends Slack alerts to the operations team automatically

## Workflow Logic
Form Submission → Date Validation (IF node) → Slack Notification

## Features
- Conditional workflow branching
- Real-time Slack automation
- Date comparison logic
- Event-based triggers

## Tech Stack
- n8n
- Slack API
- Workflow Automation

## Real-World Use Cases
- Field service management
- Customer onboarding workflows
- Appointment prioritization systems


