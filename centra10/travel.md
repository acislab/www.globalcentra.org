---
layout: centrameeting10
title: CENTRA 2027
permalink: /centra10/travel.html
"feature-img": img/centra10/CENTRA10_banner_web_new.png
published: true
hide: true
---

<style>
  .post-content > h1:first-of-type {
    font-size: 1.7em;
    color: #115985;
    margin-top: 0;
  }

  .travel-clear {
    clear: both;
  }

  .centra10-itinerary {
    display: flow-root;
    overflow: hidden;
    container-type: inline-size;
    margin: 20px 0 28px;
    border-radius: 10px;
    border: 1px solid #D8E1EE;
    background: #F2F5F9;
    font-size: 15px;
    line-height: 1.5;
    color: #2D3B4E;
  }

  .centra10-itinerary *,
  .centra10-itinerary *::before,
  .centra10-itinerary *::after {
    box-sizing: border-box;
  }

  .centra10-itinerary .itinerary-hero {
    background: #183566;
    padding: 26px 28px 24px;
    color: #FFFFFF;
  }

  .centra10-itinerary .itinerary-eyebrow {
    margin: 0 0 8px;
    font-size: 12px;
    font-weight: 700;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: #C5D6F0;
  }

  .centra10-itinerary .itinerary-title {
    margin: 0 0 8px;
    font-size: 28px;
    font-weight: 700;
    line-height: 1.2;
    color: #FFFFFF;
  }

  .centra10-itinerary .itinerary-subtitle {
    margin: 0;
    font-size: 15px;
    line-height: 1.5;
    color: #E2EBF8;
  }

  .centra10-itinerary .itinerary-body {
    padding: 20px 22px 22px;
  }

  .centra10-itinerary .itinerary-steps {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 12px;
    list-style: none;
    margin: 0 0 18px;
    padding: 0;
  }

  .centra10-itinerary .itinerary-step {
    background: #FFFFFF;
    border: 1px solid #D8E1EE;
    border-radius: 10px;
    padding: 15px 16px;
    margin: 0;
    display: flex;
    flex-direction: column;
  }

  .centra10-itinerary .step-label {
    margin: 0 0 8px;
    font-size: 12px;
    font-weight: 700;
    letter-spacing: 0.04em;
    text-transform: uppercase;
    color: #1B4079;
    line-height: 1.35;
  }

  .centra10-itinerary .step-dates {
    margin: 0 0 8px;
    font-size: 15px;
    font-weight: 700;
    line-height: 1.35;
    color: #132238;
  }

  .centra10-itinerary .step-note {
    margin: 0;
    font-size: 14px;
    line-height: 1.45;
    color: #2D3B4E;
  }

  .centra10-itinerary .itinerary-timeline {
    display: flex;
    flex-direction: column;
    gap: 12px;
    list-style: none;
    margin: 0 0 18px;
    padding: 0;
  }

  .centra10-itinerary .timeline-row {
    display: grid;
    grid-template-columns: 112px minmax(0, 1fr);
    gap: 14px;
    align-items: stretch;
    margin: 0;
  }

  .centra10-itinerary .timeline-date {
    background: #183566;
    border: 1px solid transparent;
    border-radius: 10px;
    padding: 14px 10px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    color: #FFFFFF;
  }

  .centra10-itinerary .timeline-date--meeting {
    background: #274B85;
  }

  .centra10-itinerary .timeline-dow {
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: #C5D6F0;
    line-height: 1.3;
  }

  .centra10-itinerary .timeline-date--meeting .timeline-dow {
    color: #DCE7F9;
  }

  .centra10-itinerary .timeline-day {
    font-size: 17px;
    font-weight: 700;
    line-height: 1.25;
    color: #FFFFFF;
    margin-top: 2px;
  }

  .centra10-itinerary .timeline-card {
    background: #FFFFFF;
    border: 1px solid #D8E1EE;
    border-radius: 10px;
    padding: 16px 18px;
  }

  .centra10-itinerary .timeline-heading {
    margin: 0 0 6px;
    font-size: 17px;
    font-weight: 700;
    line-height: 1.3;
    color: #132238;
  }

  .centra10-itinerary .timeline-desc {
    margin: 0;
    font-size: 14.5px;
    line-height: 1.5;
    color: #2D3B4E;
  }

  .centra10-itinerary .timeline-meta {
    margin: 8px 0 0;
    font-size: 13.5px;
    font-weight: 700;
    line-height: 1.4;
    color: #183566;
  }

  .centra10-itinerary .itinerary-bottom {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 14px;
  }

  .centra10-itinerary .itinerary-callout {
    background: #FDF6EC;
    border: 1.5px solid #B87324;
    border-radius: 10px;
    padding: 16px 18px;
  }

  .centra10-itinerary .callout-heading {
    margin: 0 0 6px;
    font-size: 16px;
    font-weight: 700;
    line-height: 1.3;
    color: #7A3E04;
  }

  .centra10-itinerary .callout-text {
    margin: 0;
    font-size: 14.5px;
    line-height: 1.5;
    color: #422508;
  }

  .centra10-itinerary .itinerary-hotels {
    background: #FFFFFF;
    border: 1px solid #D8E1EE;
    border-radius: 10px;
    padding: 16px 18px;
  }

  .centra10-itinerary .hotels-heading {
    margin: 0 0 6px;
    font-size: 16px;
    font-weight: 700;
    line-height: 1.3;
    color: #132238;
  }

  .centra10-itinerary .hotels-intro {
    margin: 0 0 6px;
    font-size: 14.5px;
    line-height: 1.45;
    color: #2D3B4E;
  }

  .centra10-itinerary .hotels-list {
    list-style: none;
    margin: 0;
    padding: 0;
  }

  .centra10-itinerary .hotels-list li {
    margin: 0 0 5px;
    font-size: 14px;
    line-height: 1.4;
    color: #2D3B4E;
  }

  .centra10-itinerary .hotels-list li:last-child {
    margin-bottom: 0;
  }

  .centra10-itinerary .itinerary-body a:not(.btn):not([role="button"]),
  .centra10-itinerary .itinerary-body a:not(.btn):not([role="button"]):visited {
    color: #1B4587 !important;
    text-decoration: underline !important;
    text-underline-offset: 2px;
  }

  .centra10-itinerary .itinerary-body a:not(.btn):not([role="button"]):hover {
    color: #0F2952 !important;
  }

  .centra10-itinerary .itinerary-body a:not(.btn):not([role="button"]):focus,
  .centra10-itinerary .itinerary-body a:not(.btn):not([role="button"]):focus-visible {
    color: #0F2952 !important;
    outline: 3px solid #183566;
    outline-offset: 2px;
    border-radius: 2px;
  }

  .centra10-itinerary .itinerary-footer {
    background: #183566;
    padding: 12px 22px;
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: 8px 16px;
    font-size: 13px;
    line-height: 1.4;
    color: #DCE6F5;
  }

  .centra10-itinerary .itinerary-footer a:not(.btn):not([role="button"]),
  .centra10-itinerary .itinerary-footer a:not(.btn):not([role="button"]):visited {
    color: #FFFFFF !important;
    text-decoration: underline !important;
    text-underline-offset: 2px;
    font-weight: 700;
  }

  .centra10-itinerary .itinerary-footer a:not(.btn):not([role="button"]):hover {
    color: #DCE6F5 !important;
  }

  .centra10-itinerary .itinerary-footer a:not(.btn):not([role="button"]):focus,
  .centra10-itinerary .itinerary-footer a:not(.btn):not([role="button"]):focus-visible {
    color: #FFFFFF !important;
    outline: 3px solid #FFFFFF;
    outline-offset: 2px;
    border-radius: 2px;
  }

  @media (max-width: 991px) {
    .centra_meeting_menu {
      float: none;
      width: 100%;
      margin: 0 0 20px 0;
    }
  }

  @media (max-width: 767px) {
    .post-content img {
      height: auto !important;
    }
  }

  @container (max-width: 599px) {
    .centra10-itinerary .itinerary-steps {
      grid-template-columns: 1fr;
    }

    .centra10-itinerary .itinerary-bottom {
      grid-template-columns: 1fr;
    }
  }

  @media (max-width: 640px) {
    .centra10-itinerary .itinerary-steps {
      grid-template-columns: 1fr;
    }

    .centra10-itinerary .itinerary-bottom {
      grid-template-columns: 1fr;
    }
  }

  @container (max-width: 520px) {
    .centra10-itinerary .itinerary-hero {
      padding: 20px 16px;
    }

    .centra10-itinerary .itinerary-title {
      font-size: 23px;
    }

    .centra10-itinerary .itinerary-body {
      padding: 16px 14px;
    }

    .centra10-itinerary .timeline-row {
      grid-template-columns: 1fr;
      gap: 0;
    }

    .centra10-itinerary .timeline-date {
      flex-direction: row;
      justify-content: flex-start;
      align-items: baseline;
      gap: 10px;
      padding: 10px 16px;
      border-radius: 10px 10px 0 0;
      text-align: left;
    }

    .centra10-itinerary .timeline-day {
      margin-top: 0;
      font-size: 16px;
    }

    .centra10-itinerary .timeline-card {
      border-radius: 0 0 10px 10px;
      border-top: 0;
      padding: 14px 16px;
    }

    .centra10-itinerary .itinerary-footer {
      padding: 12px 16px;
      flex-direction: column;
      align-items: flex-start;
      gap: 6px;
    }
  }

  @media (max-width: 540px) {
    .centra10-itinerary .itinerary-hero {
      padding: 20px 16px;
    }

    .centra10-itinerary .itinerary-title {
      font-size: 23px;
    }

    .centra10-itinerary .itinerary-body {
      padding: 16px 14px;
    }

    .centra10-itinerary .timeline-row {
      grid-template-columns: 1fr;
      gap: 0;
    }

    .centra10-itinerary .timeline-date {
      flex-direction: row;
      justify-content: flex-start;
      align-items: baseline;
      gap: 10px;
      padding: 10px 16px;
      border-radius: 10px 10px 0 0;
      text-align: left;
    }

    .centra10-itinerary .timeline-day {
      margin-top: 0;
      font-size: 16px;
    }

    .centra10-itinerary .timeline-card {
      border-radius: 0 0 10px 10px;
      border-top: 0;
      padding: 14px 16px;
    }

    .centra10-itinerary .itinerary-footer {
      padding: 12px 16px;
      flex-direction: column;
      align-items: flex-start;
      gap: 6px;
    }
  }

  .centra10-collage-wrap {
    width: 100%;
    max-width: 1100px;
    overflow: hidden;
    margin: 1rem auto 0;
  }

  .centra10-collage {
    width: calc(100% + 100px);
    max-width: none;
    height: auto;
    display: block;
  }

  @media (max-width: 768px) {
    .centra10-collage-wrap {
      overflow: visible;
    }

    .centra10-collage {
      width: 100%;
    }
  }
</style>

# Travel Information

The recommended nearest airport is [**Portland International Airport (PDX)**](https://www.flypdx.com/).

<section class="centra10-itinerary" aria-labelledby="recommended-itinerary-heading">
  <div class="itinerary-hero">
    <p class="itinerary-eyebrow">CENTRA 10 <span aria-hidden="true">&middot;</span> Corvallis, Oregon <span aria-hidden="true">&middot;</span> March 14&ndash;17, 2027</p>
    <h2 id="recommended-itinerary-heading" class="itinerary-title">Recommended travel itinerary</h2>
    <p class="itinerary-subtitle">For international visitors: fly into Portland (PDX), stay in Corvallis for the meeting, and spend the last night near the airport.</p>
  </div>
  <div class="itinerary-body">
    <ol class="itinerary-steps" aria-label="Travel booking summary">
      <li class="itinerary-step">
        <h3 class="step-label">1 <span aria-hidden="true">&middot;</span> Book your flights</h3>
        <p class="step-dates">Arrive Sat, Mar 13<br>Depart Thu, Mar 18</p>
        <p class="step-note">Both at Portland International Airport (PDX).</p>
      </li>
      <li class="itinerary-step">
        <h3 class="step-label">2 <span aria-hidden="true">&middot;</span> Book Corvallis hotel</h3>
        <p class="step-dates">Check in Mar 13<br>Check out Mar 17</p>
        <p class="step-note">Hilton Garden Inn or Marriott Courtyard. <a href="/centra10/venue.html" aria-label="Corvallis hotel details on the Venue and Lodging page">Venue page</a></p>
      </li>
      <li class="itinerary-step">
        <h3 class="step-label">3 <span aria-hidden="true">&middot;</span> Book last night at PDX</h3>
        <p class="step-dates">Check in Mar 17<br>Check out Mar 18</p>
        <p class="step-note">A hotel near the airport, so an early flight is no stress.</p>
      </li>
    </ol>
    <ol class="itinerary-timeline" aria-label="Day-by-day travel schedule">
      <li class="timeline-row">
        <div class="timeline-date">
          <span class="timeline-dow">Sat</span>
          <time class="timeline-day" datetime="2027-03-13">Mar 13</time>
        </div>
        <div class="timeline-card">
          <h3 class="timeline-heading">Land at PDX, ride to Corvallis</h3>
          <p class="timeline-desc">Take the <a href="https://groometransportation.com/oregon/">Groome Transportation shuttle</a> straight from PDX to your Corvallis hotel. It takes about 2.5 hours and stops at both the Hilton Garden Inn and the Marriott Courtyard. Prefer to drive? Rent a car: about 90 minutes.</p>
          <p class="timeline-meta">Check in at your Corvallis hotel</p>
        </div>
      </li>
      <li class="timeline-row">
        <div class="timeline-date timeline-date--meeting">
          <span class="timeline-dow">Sun&ndash;Wed</span>
          <span class="timeline-day">Mar 14&ndash;17</span>
        </div>
        <div class="timeline-card">
          <h3 class="timeline-heading">CENTRA 10 in Corvallis</h3>
          <p class="timeline-desc">The meeting runs from Sunday, March 14 through Wednesday, March 17.</p>
        </div>
      </li>
      <li class="timeline-row">
        <div class="timeline-date">
          <span class="timeline-dow">Wed</span>
          <time class="timeline-day" datetime="2027-03-17">Mar 17</time>
        </div>
        <div class="timeline-card">
          <h3 class="timeline-heading">Check out, shuttle back to PDX</h3>
          <p class="timeline-desc">After checking out of your Corvallis hotel, take the Groome shuttle to PDX. From the airport, take your PDX-area hotel&rsquo;s shuttle (or an Uber or taxi) to the hotel.</p>
          <p class="timeline-meta">Check in at your airport hotel</p>
        </div>
      </li>
      <li class="timeline-row">
        <div class="timeline-date">
          <span class="timeline-dow">Thu</span>
          <time class="timeline-day" datetime="2027-03-18">Mar 18</time>
        </div>
        <div class="timeline-card">
          <h3 class="timeline-heading">Fly home</h3>
          <p class="timeline-desc">Take the hotel shuttle from your airport hotel to PDX for your departure.</p>
        </div>
      </li>
    </ol>
    <div class="itinerary-bottom">
      <aside class="itinerary-callout" aria-labelledby="early-flight-heading">
        <h3 id="early-flight-heading" class="callout-heading">Leaving PDX early on March 18?</h3>
        <p class="callout-text">Spend that last night in a hotel near PDX rather than in Corvallis. The Corvallis shuttle and drive take too long for an early-morning flight.</p>
      </aside>
      <div class="itinerary-hotels" aria-labelledby="pdx-hotels-heading">
        <h3 id="pdx-hotels-heading" class="hotels-heading">Hotels within 2 miles of PDX</h3>
        <p class="hotels-intro">All offer airport shuttles:</p>
        <ul class="hotels-list">
          <li>Country Inn &amp; Suites by Radisson, Portland International Airport</li>
          <li>Radisson Hotel Portland Airport</li>
          <li>Holiday Inn Portland-Airport I-205</li>
          <li>Tru by Hilton Portland Airport</li>
          <li>Embassy Suites by Hilton Portland Airport</li>
        </ul>
      </div>
    </div>
  </div>
  <div class="itinerary-footer">
    <span>CENTRA 10 <span aria-hidden="true">&middot;</span> March 14&ndash;17, 2027 <span aria-hidden="true">&middot;</span> Corvallis, Oregon</span>
    <a href="/centra10/venue.html">Corvallis Venue &amp; Lodging</a>
  </div>
</section>

<div class="travel-clear"></div>

## Ground Transportation from PDX to Corvallis

There is an hourly shuttle service available through [Groometransportation Oregon](https://groometransportation.com/oregon/) that you can book online to travel from PDX airport, with drop-offs at both the Courtyard Marriott in downtown Corvallis and the Hilton Garden Inn near the OSU campus. **The shuttle commute takes approximately 2.5 hours and fares are currently $59-$69 for adults**.

Once you arrive in PDX, locate the exit from Baggage Claim closest to carousel 10 out to the roadway. Use the crosswalk to access Island 2. Proceed to the Scheduled Airporter pickup location.

If you plan to rent a car, several rental car companies are available at PDX at [Portland Airport Rental Cars](https://www.flypdx.com/GroundTransportation/RentalCars); the drive to Corvallis is approximately 80 miles (130 km) and takes approximately 1 hour and 45 minutes, depending on traffic.

## Things to do beyond CENTRA

We hope you are able to spend some extra time and enjoy what makes Oregon a unique travel destination for food, wine, culture, and outdoors activities! March can still be relatively cold, so especially for outdoor hikes at elevation and near the coast, check the weather and dress appropriately.

### Light hikes in Corvallis (Rental car, or Uber/Lyft)

[OSU Research Forests](https://www.visitcorvallis.com/account/osu-research-forests) (~15 minutes from downtown): there are several trails for light hiking in OSU's McDonald-Dunn research and demonstration forests and Peavy Arboretum.

[Chip Ross Park](https://www.corvallisoregon.gov/parksrec/page/chip-ross-park-and-natural-area) (~15 minutes from downtown): beautiful views of Corvallis, the Willamette Valley, the Coast Range and the Cascade Mountain.

### Corvallis day trips (rental car required)

[Mary's Peak](https://www.visitcorvallis.com/marys-peak) (~45 minutes from Corvallis): weather permitting, a scenic drive up the highest peak in the Oregon Coast Range, with gorgeous views from the peak.

[Alsea Falls](https://oregonwild.org/resource/alsea-falls/) (~45 minutes from Corvallis): light hike also in the heart of the Oregon Coast Range, surrounded by Pacific Northwest forest, streams, and waterfalls.

[Newport](https://www.discovernewport.com/) (~60 minutes from downtown Corvallis): fishing town vibes with little shops, seafood restaurants, sea lion dock, and coastal lookouts in [Newport's Historic Bayfront](https://www.discovernewport.com/bayfront), [Nye Beach](https://www.discovernewport.com/nye-beach) and [Yaquina Head Lighthouse](https://www.discovernewport.com/post/exploring-newport-s-lighthouses-and-coastal-lookouts).

[Wineries](https://www.willamettevalley.org/tasting-rooms): there are many wineries with tasting rooms along the Willamette Valley. Note that tasting room availability is seasonal and not all wineries are open in March, so please check before you consider going. Recommendation: [Lumos Winery](https://lumoswine.com/) (~20 minutes from downtown Corvallis)

Skiing: Mount Hood is about 90 minutes away from Portland and home to ski resorts: Timberline Lodge, Mt. Hood Meadows, Mt. Hood Skibowl ([visit the Mt. Hood National Forest website](https://www.fs.usda.gov/r06/mthood) for more information) (rental car required for access)

<div class="centra10-collage-wrap">
<img class="centra10-collage" src="/img/centra10/CENTRA10_collage.png" alt="Things to do in Corvallis and surrounding areas; photos by Renato Figueiredo">
</div>
