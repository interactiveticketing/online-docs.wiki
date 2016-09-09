---
title: |
    <span id="_8g96jdpow54s" class="anchor"></span>Google Analytics Tracking
    (*analytics.js*)
...

Updated 12/15/2014

> [*ga(‘create’, trackingID, options)
> docs*](#gacreate-trackingid-options-docs)
>
> [*ga(‘send’, ‘event’, options) docs*](#gasend-event-options-docs)
>
> [*ga(‘send’, ‘pageview’, options)
> docs*](#gasend-pageview-options-docs)
>
> [*ga(‘require’, ‘ecommerce’) docs*](#garequire-ecommerce-docs)
>
> [*ga(‘ecommerce:addTransaction’, options)
> docs*](#gaecommerceaddtransaction-options-docs)
>
> [*ga(‘ecommerce:addItem’, options)
> docs*](#gaecommerceadditem-options-docs)
>
> [*ga(‘ecommerce:send’) docs*](#gaecommercesend-docs)

ga(‘create’, *trackingID*, *options*) [*docs*](https://developers.google.com/analytics/devguides/collection/analyticsjs/)
=========================================================================================================================

Initialize tracking. This must be done before anything else.

**Tracking ID**

Comes in the format “UA-xxxxxxxxx-x”. Provided by API on
event.googleAnalytics.

**Options**

-   cookieDomain: 'inteactiveticketing.com'
    > [*docs*](https://developers.google.com/analytics/devguides/collection/analyticsjs/field-reference#cookieDomain)

-   allowLinker: true
    > [*docs*](https://developers.google.com/analytics/devguides/collection/analyticsjs/field-reference#allowLinker)

**Example**

ga('create', 'UA-123456789-1', {

cookieDomain: 'secure.interactiveticketing.com',

allowLinker: true

});

ga(‘send’, ‘event’, *options*) [*docs*](https://developers.google.com/analytics/devguides/collection/analyticsjs/events#implementation)
=======================================================================================================================================

The purchase system pushes an event every time the page changes.

**Options**

-   eventCategory: Interactive Ticketing

-   eventAction:

    -   Ticket Selection Step

    -   Shopping Cart View

    -   Payment Form

    -   Final Review Step

    -   Print Tickets

    -   Help Area

    -   Help - Lookup Order to Reprint

    -   Help - Change Name on Tickets

    -   Help - Trouble Printing

    -   Help - Credit Card Trouble

    -   Help - Question / Request Form

    -   Emailed Friends

-   eventLabel: Event Title - Form Title

-   eventValue: 1

ga(‘send’, ‘pageview’, *options*) [*docs*](https://developers.google.com/analytics/devguides/collection/analyticsjs/pages)
==========================================================================================================================

The purchase system pushes a pageview event every time the page changes.

**Format**

The page “name” is a snake-cased concatenation of “Interactive
Ticketing,” the event title, the event form name, and the following page
names:

-   ticket\_selection\_step

-   shopping\_cart\_view

-   payment\_form

-   final\_review\_step

-   print\_tickets

-   help\_area

-   help\_lookup\_order\_to\_reprint

-   help\_change\_name\_on\_tickets

-   help\_trouble\_printing

-   help\_credit\_card\_trouble

-   help\_question\_request\_form

-   emailed Friends

**Example**

ga(‘send’,

‘pageview’,

‘/interactive\_ticketing/clays\_500\_system/purchase\_form/ticket\_selection\_step’);

ga(‘require’, ‘ecommerce’) [*docs*](https://developers.google.com/analytics/devguides/collection/analyticsjs/ecommerce)
=======================================================================================================================

Initializes e-commerce functionality by downloading a separate script.
Required for ga.send(‘ecommerce:\*’, …) calls.

ga(‘ecommerce:addTransaction’, *options*) [*docs*](https://developers.google.com/analytics/devguides/collection/analyticsjs/ecommerce#addTrans)
===============================================================================================================================================

The purchase system creates a new e-commerce transaction whenever an
order is completed (and the user navigates to the print page).

**Options**

-   id: order.orderId

-   affiliation: event.title

-   revenue: order.grandTotal

ga(‘ecommerce:addItem’, options) [*docs*](https://developers.google.com/analytics/devguides/collection/analyticsjs/ecommerce#addItem)
=====================================================================================================================================

After creating a transaction, order items are pushed.

**Options**

-   id: order.orderId

-   name: title of the ticket

-   sku:

-   price: dollar amount

-   quantity: number of tickets of this type purchased

ga(‘ecommerce:send’) [*docs*](https://developers.google.com/analytics/devguides/collection/analyticsjs/ecommerce#sendingData)
=============================================================================================================================

Submits the e-commerce transaction.
