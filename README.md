# DreamTrip

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/dreamtrip-logo-on-white.svg">
    <img src="assets/dreamtrip-logo.svg" alt="DreamTrip" width="232">
  </picture>
</p>

DreamTrip is a hotel metasearch product for travelers comparing prices across booking sites. The design challenge was to let someone switch between **which hotel**, **which neighborhood** and **which offer** without losing their place.

**[Explore DreamTrip in English](https://dreamtrip.ru/?lang=en)** · [Search results](#comparing-hotels) · [Map design](#comparing-location-and-price) · [Business model](#acquisition-and-unit-economics)

## My role

As co-founder, CEO and CPO, I designed the desktop and mobile experience, hired and managed the team, coordinated frontend delivery and negotiated with booking partners and contractors. My co-founder led backend engineering. We shipped the product in English and Russian.

## Starting a search

Travelers who know their destination can enter a city, dates and guests in one form. Those still exploring can start with a destination card. Both paths lead to the same results.

![English search page with the search form above destination cards](assets/live-home-en.png)

I kept the calendar open after the first click. Highlighting the nights between check-in and check-out lets travelers check the length of their stay before searching.

![Calendar showing a stay from December 12 to December 16](assets/live-dates-en.png)

## Comparing hotels

Opening a separate page for every hotel makes it hard to compare rooms. I put a gallery inside each result so travelers can browse photos with arrows on desktop or swipe on mobile. Selecting a photo opens the full-size view.

On desktop, photos, hotel details and offers sit side by side. On mobile, they stack in a single card with a shortcut to the map.

<p align="center">
  <img src="assets/moscow-search-desktop-example-en.png" alt="Desktop Moscow search results with illustrative Four Seasons prices of 68,000, 69,000 and 70,000 rubles" width="71%">
  <img src="assets/moscow-search-mobile-example-en.png" alt="Mobile Moscow search results with all three illustrative Four Seasons offers expanded" width="26%">
</p>

*The Moscow examples use illustrative prices for the Four Seasons.*

## Comparing location and price

The desktop map needed room for both the map and a useful list of hotels. I reused the mobile card in the left column. Selecting a hotel connects its details to the matching price marker and keeps the surrounding options in view.

![Desktop map of Dubai with Atlantis, The Palm selected in both the results and the map](assets/live-map-desktop-en.png)

On mobile, tapping a price opens the hotel card. Tapping the map again dismisses it, giving the space back to the map.

<p align="center">
  <img src="assets/live-map-mobile-en.png" alt="Dubai mobile map with Atlantis, The Palm selected" width="48%">
  <img src="assets/live-map-mobile-unselected-en.png" alt="Mobile map of central Dubai showing hotel prices with no hotel selected" width="48%">
</p>

## Choosing a booking provider

After choosing a hotel, travelers still have to decide where to book. The card keeps the leading offer visible and lets them expand **All offers** to compare rates for the same property. Selecting an offer takes them to the provider to complete the booking.

![Illustrative rates for Four Seasons Hotel Moscow from Yandex Travel, Trip.com and Ostrovok](assets/four-seasons-offers-example-en.png)

## Bringing visitors in through search

A visitor landing on a city page from a search engine may have no dates yet. I designed a page for each destination with its own URL, title and description. Visitors can browse estimated nightly rates before choosing dates. **Check prices** opens the calendar and starts a search for that stay.

<p align="center">
  <img src="assets/live-dubai-list-desktop-en.png" alt="Desktop Dubai destination page showing an estimated nightly price for Atlantis, The Palm" width="71%">
  <img src="assets/live-dubai-list-mobile-en.png" alt="Mobile Dubai destination page showing an estimated nightly price for Atlantis, The Palm" width="26%">
</p>

## Acquisition and unit economics

The model was affiliate commission on completed bookings. I ran paid traffic tests and modeled how much we could afford to spend per visitor.

The key question was what happened after a traveler left DreamTrip. A click on a partner offer only generated revenue if the traveler went on to complete a qualifying booking. I used that distinction to evaluate acquisition costs.

**Expected commission per visit** = share of visits with a partner click × booking conversion after the click × average commission per qualifying booking.

This gave us a ceiling for the cost of a paid visit before operating expenses. It also explained why a change that increased outbound clicks could still leave the economics unchanged if those visitors booked less often.
