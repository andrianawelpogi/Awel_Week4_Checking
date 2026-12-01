Gearhead Auto Hub

1. Overview

Gearhead Auto Hub is a static HTML, CSS, and JavaScript website for an auto and motorcycle repair shop in Baguio City. It requires no frameworks, databases, or build tools—just open it in a browser.

2. Pages & What They Do

index.html (Home): Shop introduction, highlight banner, and 6 clickable cards that play .m4a audio descriptions.

product.html (Products): Displays 10 parts in a 4-column grid with prices and external Shopee purchase links.

services.html (Services): Lists 10 flat-rate repair services with photos (click any photo to enlarge) and pricing.

currentRepair.html (Staff Queue): Form to log new repair jobs, calculate total fees, update statuses (Waiting, In Progress, Completed), and track revenue.

track.html (Customer TV Screen): Live queue display board showing Now Serving, Waiting, and Ready for Pickup. Launched from currentRepair.html.

contact.html (Contact): Shop location, hours, phone/email info, and a validated inquiry form.

3. How Live Queue Sync Works

Repair jobs are saved in the browser's localStorage (gearhead_repair_queue_v3).

When staff add or update a job in currentRepair.html, it automatically updates track.html in real time using localStorage and BroadcastChannel.

Important: Keep both pages open in the same browser (and preferably run via a local server like VS Code Live Server) so they stay synced.

4. Required Media Files

Keep all image and audio files in the same root folder as the .html files:

Logo & Banner: logo.png, banner.jpg

Home Images: repairBays.jpg, inventory.webp, diagnostic.jpg, customerComfort.jpeg, protocols.png, warranty.jpg

Home Audio: State of the art repair bays.m4a, Computerized Scanners.m4a, Genuine parts inventory.m4a, Customer Comfort lounge.m4a, Strict safety protocols.m4a, Service warranty guarantee.m4a

Product Images: Oil.avif, BrakePad.jpg, Battery.jpg, SparkPlug.jpg, Coolant.jpg, airFilter.jpg, FilterCanister.png, wiperBlade.jpg, gearoil.jpg, tireSealant.jpg

Service Images: CVT tuning.jpg, Computerized Scanner Diagnostic.jpg, Brake System overhaul.jpg, change oil.jpg, Suspension Rebuild.avif, Fuel injector cleaning.jpg, Elictrical system diagnostic.avif, cooling system flush.jpg, wheel alignment.jpg, valve clearance adjustment.jpg

5. Quick Notes

Contact Form Rules: Names must be capitalized (e.g., Juan Dela Cruz), contacts must be a valid email or PH phone number, and messages need at least 10 characters.

Data Reset: Clearing browser cache/site data will erase saved queue entries.