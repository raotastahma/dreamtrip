# DreamTrip | Designing a hotel search product

As DreamTrip's CEO and CPO, I led the product, designed the UX and UI, and built every screen in Figma. I recruited the team, organized delivery and directed the frontend team's work. I negotiated with partners and external contractors. My co-founder led backend engineering.

![DreamTrip hotel search screen with destination, travel dates and guest count above destination cards](assets/hotel-search.png)

*Founder-provided screenshot of the Russian-language product. The headline reads “We'll help you find the lowest hotel prices.”*

## A bilingual product on the same routes

Travelers can switch languages and keep the same page, dates and filters in the URL. The switcher sets `lang=en` or `lang=ru` and preserves the other query parameters. Try the hotel search in [English](https://dreamtrip.ru/?lang=en) or [Russian](https://dreamtrip.ru/?lang=ru).

The English interface covers destinations, dates, guests, filters, results, errors, FAQs and contacts. Selected search requests fall back to Russian when the provider cannot return English data, so travelers may see some hotel or destination details in Russian.

## One screen, two starting points

A traveler who already knows where to go can enter a destination, arrival and departure dates, and the number of guests in a single row. The search button sits at the end of that row. The form follows the order of decisions someone makes when planning a stay.

A traveler still choosing a destination has a second way in. Below the form, large cards show Moscow, Saint Petersburg and Kazan. Putting these entry points on one screen lets a traveler start with a place in mind or browse concrete suggestions.

## From dates to a comparable offer

**Choose the stay.** In my Figma handoff, selecting an arrival date keeps the calendar open and advances it to departure. The range stays highlighted as the traveler chooses the last day. The frontend team had an explicit rule for when to close the calendar: after the second date is selected.

![Original Figma design showing an arrival date selected and the departure calendar open](assets/figma-dates.png)

**Compare the same property across providers.** On desktop, I grouped the property photo, location and amenities on the left and prices for the same stay on the right. The card shows up to three additional offers up front. “All offers” keeps the rest available without making every hotel card taller.

![Original desktop Figma design for a hotel card with competing offers](assets/figma-offers.png)

**Keep the decision visible on mobile.** The narrow card puts the stay length, room conditions, price and primary action together below the property details. Secondary offers sit behind a single control.

<img src="assets/figma-mobile.png" alt="Original mobile Figma design with the price, booking provider and all-offers action" width="290">

*These three images are exports from my original Figma handoff. Prices and dates are design examples.*

## From design to delivery

I owned the product decisions and the Figma screens that communicated them. I assembled the team, coordinated frontend delivery, and handled conversations with partners and outside contractors. Backend engineering belonged to my co-founder. This case study shows the interface and the decisions I was responsible for.
