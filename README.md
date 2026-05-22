<img width="708" height="199" alt="image" src="https://github.com/user-attachments/assets/48eb05be-1fe5-4d75-931a-7ae25617023c" />
# Weekend Trip Scout V1

An automated pipeline that emails me every Wednesday with the cheapest direct flights from Charlotte for that weekend, sorted by price.

## What It Does

- Runs automatically every Wednesday at 9am
- Searches direct flights from Charlotte (CLT) to 12 curated destinations
- Filters to nonstop flights only
- Returns the 2 cheapest options per destination
- Sorts all results by price across all cities
- Delivers a formatted HTML email with the full flight table

## Built With

- n8n — workflow automation and scheduling
- SerpApi Google Flights — live flight data
- JavaScript — date calculation, data parsing, email formatting
- Gmail — automated email delivery

## Why I Built It

I wanted a way to take spontaneous weekend trips without spending hours searching for flights. This pipeline does the research automatically and delivers the options to my inbox — I just decide if anything looks worth booking.

## Sample Output

A weekly email showing destination, price, departure time, arrival time, duration, and airline — sorted cheapest to most expensive across all cities.
