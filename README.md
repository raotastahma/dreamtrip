# DreamTrip | a hotel metasearch product

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/dreamtrip-logo-on-white.svg">
    <img src="assets/dreamtrip-logo.svg" alt="DreamTrip" width="232">
  </picture>
</p>

DreamTrip helps travelers compare hotel prices across booking providers and choose where to book. Our team built DreamTrip by hand before the generative AI boom. I designed every UX and UI screen.

As CEO and CPO, I ran operations, recruited and managed the team, coordinated frontend delivery, and negotiated with partners and external contractors. I ran paid traffic tests and modeled the unit economics to assess what we could afford to spend acquiring a traveler. My co-founder led backend engineering.

The site supports English and Russian.

![Live English homepage with destination, dates and guests above popular destination cards](assets/live-home-en.png)

## Two ways to start a search

Travelers with a destination in mind can enter the place, dates and guest count in one form. Travelers still deciding can start with the destination cards below it. Both paths lead into the same hotel search experience.

After travelers choose a check-in date, the calendar stays open. It highlights the nights in their stay as they choose a check-out date.

![Live date picker with 12 December selected for check-in and the range through 16 December highlighted for check-out](assets/live-dates-en.png)

## Browse hotel results

On desktop, I placed the photo, hotel details and price side by side so travelers can scan the results quickly. They can sort by rating or price, apply filters, or open the map from the controls above the list. On mobile, each card stacks the details and price below the photo, with a shortcut to its location on the map.

<p align="center">
  <img src="assets/live-dubai-list-desktop-en.png" alt="Desktop hotel results for Dubai with the photo, details and estimated price for Atlantis, The Palm" width="71%">
  <img src="assets/live-dubai-list-mobile-en.png" alt="Mobile hotel results for Dubai with the photo, details and estimated price for Atlantis, The Palm" width="26%">
</p>

## Compare location and price together

For the desktop map view, I brought the compact mobile hotel cards into a narrow results column beside the map. This keeps the property's details and price visible while the traveler considers its location. Reusing the mobile layout reduced duplicate design and engineering work. Travelers can jump between properties in the list and on the map, highlight the corresponding result, and open the map centered on a property.

![Desktop map of Dubai with Atlantis, The Palm selected in the results and highlighted on the map](assets/live-map-desktop-en.png)

<p align="center">
  <img src="assets/live-map-mobile-en.png" alt="Dubai mobile map with Atlantis, The Palm selected" width="48%">
  <img src="assets/live-map-mobile-unselected-en.png" alt="Mobile map of central Dubai showing hotel prices with no hotel selected" width="48%">
</p>

*On mobile, tap a price marker to open the hotel card. Tap an empty area to dismiss the card and continue exploring the map.*

## Compare offers for the same hotel

I designed the offer cards to compare booking providers for the same property. The main offer stays prominent, with additional offers available in the card. Booking continues on the selected provider's website.

![Four Seasons Hotel Moscow with a room photo and offers from Yandex Travel, Trip.com and Ostrovok](assets/live-four-seasons-offers-en.png)

## A search form that fits mobile

On a narrow screen, the destination gets its own row, the two dates stay together, and the guest selector sits above the search action. The destination cards remain available below the form.

<img src="assets/live-mobile-en.png" alt="Live English mobile homepage with stacked search fields and destination cards" width="390">

## Try the product

Choose a destination, select check-in and check-out, set the guest count, and search. In the results, use filters to narrow the list or open **Map** to compare locations. Try it at [dreamtrip.ru](https://dreamtrip.ru/?lang=en).
