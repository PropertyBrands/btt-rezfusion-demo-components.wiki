Each channel may configure a page to host the screen users are redirected to after performing a successful booking. 

### Installation

Installation is the same as other the Rezfusion components. Simply add the following HTML element on a page where the Hub script source is included:

`<div id="booking-confirmation"></div>`

To enable confirmation page functionality log into Hub, and select the channel you'd like to administer. Once you are managing the proper channel. There are 2 fields to configure:

 - Booking Confirmation Element
 - SPS Confirmation Page URL

The SPS confirmation page URL should be a full path with the domain and protocol.

Lastly, Bluetent must configure the appropriate CORS Referrers for you inside the SPS PCI payment system. This value is the list of domains that should be allowed to fetch booking data. Please contact us as https://support.bluetent.com to have this value configured.

### How it Works

The confirmation page component will automatically fetch booking a booking when an `oid` query parameter is present. This parameter is a shared secret between the users browser, and a session identifier on the SPS PCI payment service. The confirmation page will only be visible to the user who made the booking. It will only be available one week.

### Tracking conversions

When a Rezfusion Hub booking confirmation component mounts and successfully fetches order data. It pushes information into the `dataLayer`. The `dataLayer` is a global variable attached to the `window` object in the browser. The booking component pushes information in the form of:

```
{
  "event": "hub.ecom.conf",
  "order": {
    "items": [
      {
        "itemInfo": {
          "engine": "weblink",
          "source": "DV12",
          "ID": "Trails End",
          "name": "Trails End",
          "type": 8,
          "price": 4223.5,
          "tax": null,
          "currency": "USD",
          "savings": null,
          "params": {
            "rcav": {
              "begin": "2019-04-13",
              "end": "2019-04-20",
              "adult": 1,
              "child": 0,
              "IDs": {
                "8": [
                  "Trails End"
                ]
              }
            }
          },
          "displayName": null,
          "displayDetail": null,
          "quantityOptions": null,
          "dateOptions": null
        },
        "params": [
          {
            "begin": "2019-04-13",
            "end": "2019-04-20",
            "adult": "1",
            "child": "0",
            "IDs": {
              "8": [
                "Trails End"
              ]
            }
          }
        ]
      }
    ],
    "charges": [
      {
        "name": "Trails End",
        "description": null,
        "base": 3500,
        "tax": 402.5,
        "total": 3902.5,
        "savings": null,
        "savings_tax": null,
        "savings_total": null,
        "option": 0,
        "refundable": null,
        "declined": null,
        "accepted": null,
        "currency": "USD",
        "engine": "weblink",
        "source": "DV12",
        "category": "Lodging",
        "id": "Trails End"
      },
      {
        "name": "Cleaning Fee",
        "description": null,
        "base": 150,
        "tax": 0,
        "total": 150,
        "savings": null,
        "savings_tax": null,
        "savings_total": null,
        "option": 0,
        "refundable": null,
        "declined": null,
        "accepted": null,
        "currency": "USD",
        "engine": "weblink",
        "source": "DV12",
        "category": null,
        "id": null
      },
      {
        "name": "Housekeeping 5 Bedroom",
        "description": null,
        "base": 80,
        "tax": 0,
        "total": 80,
        "savings": null,
        "savings_tax": null,
        "savings_total": null,
        "option": 0,
        "refundable": null,
        "declined": null,
        "accepted": null,
        "currency": "USD",
        "engine": "weblink",
        "source": "DV12",
        "category": null,
        "id": null
      },
      {
        "name": "Linen service Charge",
        "description": null,
        "base": 40,
        "tax": 0,
        "total": 40,
        "savings": null,
        "savings_tax": null,
        "savings_total": null,
        "option": 0,
        "refundable": null,
        "declined": null,
        "accepted": null,
        "currency": "USD",
        "engine": "weblink",
        "source": "DV12",
        "category": null,
        "id": null
      },
      {
        "name": "Reservation Fee",
        "description": null,
        "base": 51,
        "tax": 0,
        "total": 51,
        "savings": null,
        "savings_tax": null,
        "savings_total": null,
        "option": 0,
        "refundable": null,
        "declined": null,
        "accepted": null,
        "currency": "USD",
        "engine": "weblink",
        "source": "DV12",
        "category": null,
        "id": null
      },
      {
        "name": "Travel Insurance",
        "description": null,
        "base": 274.53,
        "tax": 0,
        "total": 274.53,
        "savings": null,
        "savings_tax": null,
        "savings_total": null,
        "option": 8,
        "refundable": null,
        "declined": null,
        "accepted": null,
        "currency": "USD",
        "engine": "weblink",
        "source": "DV12",
        "category": null,
        "id": null
      }
    ],
    "scheduledPayments": [
      {
        "name": null,
        "description": null,
        "amount": 4223.5,
        "amountPaid": null,
        "currency": "USD",
        "dueDate": 1553493600,
        "engine": "weblink",
        "source": "DV12"
      }
    ],
    "terms": [
      {
        "name": "Rental Agreement",
        "termsText": "Web Rental Agreement.  This area has room for numerous paragraphs that are meant to highlight the terms of your rental contract.  It is not the area to be placing the entire contract.\u003Cp\u003EIt is also the place where you could place a disclaimer, such as\u003Cb\u003E \u0022This act constitutes a rental agreement only and is not a legally binding contract.  It is subject to errors and omissions in availability, pricing and terms, and is subject to withdrawal without notice.\u0022\u003C\/b\u003E\n\u003Cp\u003E\n\u003Cb\u003EPLEASE NOTE:\u003C\/b\u003E  You have the option of declining travel Insurance by entering the Promo Code, \u003Cfont color=\u0027blue\u0027\u003E\u003Cb\u003EDeclineCSA\u003C\/b\u003E\u003C\/font\u003E in the \u0022Promo Code\u0022 Field below.",
        "format": "html",
        "engine": "weblink",
        "source": "DV12"
      },
      {
        "name": "Reservation Contract",
        "termsText": "Reservation Contract.  This area has room for numerous paragraphs that are meant to highlight the terms of your rental contract.  It is \u003CB\u003ETHE\u003C\/B\u003E area to be placing the entire contract.\u003Cp\u003EIt is also the place where you could place a disclaimer, such as \u0022This act constitutes a rental agreement only and is not a legally binding contract.  It is subject to errors and omissions in availability, pricing and terms, and is subject to withdrawal without notice.\u0022\n\n\u003Cul\u003E\n            \u003Cli\u003EExchange bath towels\u003C\/li\u003E\n            \u003Cli\u003EMake the bed\u003C\/li\u003E\n            \u003Cli\u003EEmpty trash\u003C\/li\u003E\n            \u003Cli\u003ERefresh in-room amenities: soap, shampoo, lotions, dish soap, sponges and paper products.\u003C\/li\u003E\n\u003C\/ul\u003E",
        "format": "html",
        "engine": "weblink",
        "source": "DV12"
      }
    ],
    "paymentTypes": [
      true,
      true,
      true,
      true,
      true
    ],
    "requireCVV": false,
    "totalPrice": 2987.6,
    "chargesSubTotal": 2287,
    "chargesGrandTotal": 3210.01,
    "chargesTaxTotal": 2386.20,
  },
  "conf": "7043",
  "addresses": {
    "firstname": "LESTER",
    "lastname": "TESTER",
    "email": "tester@bluetent.com",
    "phone": [
      "8005551212",
      ""
    ],
    "address_line1": "110 Nowhere Street",
    "address_line2": "",
    "address_city": "Fake City",
    "address_state": "AK",
    "address_postal": "11111",
    "address_country": "US"
  }
}
```