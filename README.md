Data Alcott Auctions — Premium Auction \& Bidding Platform

Task ID: WD-AUC-003
Student Code: DAS-AUC-003
Domain: Auction House
Internship Program: Data Alcott Systems — Free Web Development Internship
Task Reference Link: https://www.freeinternships.in/web-development-internship/web-development-free-internship-premium-auction-bidding-platform-wd-auc-003.php

Project Overview

Data Alcott Auctions is a responsive, 9-page luxury online auction house and real-time bidding platform built using semantic HTML5, modern CSS3, and vanilla JavaScript with client-side localStorage state persistence.

Key Pages \& Features

1. index.html (Home \& Featured Saleroom): Hero showcase, department quick-filters, live countdown featured lots, and recent hammer results.
2. auctions.html (Live Auctions Catalog): Multi-criteria filtering by department (Art \& Paintings, Antiques \& Collectibles, Jewelry \& Watches, Luxury \& Automobiles), keyword search, dynamic sorting, and watchlist toggling.
3. detail.html (Lot Detail \& Live Bidding Engine): Dynamic lot loading via URL query parameters (?id=AUC-101), real-time second-by-second countdown timer, minimum bid increment validation, quick-increment buttons, and live bid history feed.
4. dashboard.html (Bidder \& Seller Dashboards):
• Bidder Dashboard: Tracks active bids, winning/outbid status, total exposure, and saved watchlist lots.
• Seller Dashboard: Enables consignors to publish new auction lots directly to the live catalog and monitor incoming bids.
5. auth.html (Client Login \& Registration): Account creation and sign-in flow with role selection (Bidder, Seller, or Both) and persistent session state.
6. register-bid.html (Bidder Verification \& Paddle Issuance): Collector KYC verification form that issues a unique digital paddle ID (DA-XXXX).
7. about.html (Heritage \& Provenance): Overview of authentication standards, specialist grading, and global insured logistics.
8. blog.html (Journal \& Market Intelligence): Collector essays and valuation guides with an interactive full-article reader modal.
9. contact.html (Client Concierge \& Valuations): Department-routed valuation inquiry form with instant reference code generation and saleroom contact details.

Setup \& Usage Instructions

No build tools, package managers, or external databases are required.

1. Clone or Download the Repository:bash
git clone https://github.com/VarshiniKanduri/auction-house-website.git
cd auction-house-website
Use code with caution.
2. Run Locally:
• Open index.html directly in any modern web browser (Chrome, Edge, Firefox, or Safari), or launch with the VS Code Live Server extension.
3. Reset Demo Data (Optional):
• All bids, new consignments, and user sessions are stored locally in browser localStorage (alcott\_auctions, alcott\_watchlist, alcott\_user, alcott\_bidder\_kyc). Clear browser site storage to reset to the default catalog.

