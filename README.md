# Rent-a-Car Lead + Booking Automation (n8n)

Built by Farman Sono. An n8n workflow that answers a rent-a-car enquiry in seconds, saves the booking, and alerts the owner — every time, including at night.

## What it does

1. An enquiry comes in — customer name, phone, car type, pickup and return dates, city (form or WhatsApp).
2. The customer gets an instant reply confirming their exact request.
3. The booking is written into a record and the owner is alerted immediately with the customer's details.
4. If the customer has not confirmed within 2 hours, one polite follow-up asks if they want the car held. Confirmed customers get no follow-up.

## Files

- `rentacar-lead-booking.n8n.json` — the complete workflow. Import it into n8n and connect your own accounts: your WhatsApp Business number at the three send steps and your own Google Sheet at the save step. No passwords or keys are stored in the file.

## Tested

Tested end to end on 2026-11-14 with two test enquiries: both received a customer reply, a saved record and an owner alert; the customer who confirmed got no follow-up, the one who stayed quiet got exactly one.
