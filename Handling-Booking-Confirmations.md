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

### Tracking conversions with Google Tag Manager

When a Rezfusion Hub booking confirmation component mounts and successfully fetches order data. It pushes information into the `dataLayer`. The `dataLayer` is a global variable attached to the `window` object in the browser. Rezfusion Hub will automatically use the variable name `dataLayer`, but this value may be configured per channel in the event a host application is using something besides `dataLayer`.

#### `dataLayer` Values

The booking component pushes information in the form of:

```
{
 "event": "hub.ecom.conf",
  "order": {
    "items": [
      {
        "itemInfo": {
          "engine": "weblink",
          "source": "DV12",
          "type": 8,
          "ID": "Unit A",
          "name": "Lockoff A",
          "params": {
            "rcav": {
              "begin": "2019-05-18",
              "end": "2019-05-25",
              "adult": 1,
              "child": 0,
              "IDs": {
                "8": [
                  "Unit A"
                ]
              }
            }
          },
          "price": 5653.5,
          "currency": "USD",
          "savings": null
        },
        "params": {
          "rcav": {
            "begin": "2019-05-18",
            "end": "2019-05-25",
            "adult": "1",
            "child": "0",
            "IDs": {
              "8": [
                "Unit A"
              ]
            }
          }
        }
      }
    ],
    "charges": [
      {
        "id": "Unit A",
        "engine": "weblink",
        "source": "DV12",
        "name": "Lockoff A",
        "base": 4900,
        "tax": 563.5,
        "total": 5463.5,
        "currency": "USD",
        "option": 0,
        "category": "Lodging",
        "savings": null,
        "savings_tax": null,
        "savings_total": null
      },
      {
        "id": null,
        "engine": "weblink",
        "source": "DV12",
        "name": "Cleaning Fee",
        "base": 150,
        "tax": 0,
        "total": 150,
        "currency": "USD",
        "option": 0,
        "category": null,
        "savings": null,
        "savings_tax": null,
        "savings_total": null
      },
      {
        "id": null,
        "engine": "weblink",
        "source": "DV12",
        "name": "Linen service Charge",
        "base": 40,
        "tax": 0,
        "total": 40,
        "currency": "USD",
        "option": 0,
        "category": null,
        "savings": null,
        "savings_tax": null,
        "savings_total": null
      },
      {
        "engine": "weblink",
        "source": "DV12",
        "name": "Travel Insurance",
        "base": 367.48,
        "tax": 0,
        "total": 367.48,
        "option": 8,
        "currency": "USD"
      }
    ],
    "scheduledPayments": [
      {
        "engine": "weblink",
        "source": "DV12",
        "amount": 1375,
        "dueDate": 1554876000,
        "currency": "USD"
      },
      {
        "engine": "weblink",
        "source": "DV12",
        "amount": 4278.5,
        "dueDate": 1555567200,
        "currency": "USD"
      }
    ],
    "terms": [
      {
        "name": "Rental Agreement",
        "termsText": "Web Rental Agreement.  This area has room for numerous paragraphs that are meant to highlight the terms of your rental contract.  It is not the area to be placing the entire contract.\u003Cp\u003EIt is also the place where you could place a disclaimer, such as\u003Cb\u003E \u0022This act constitutes a rental agreement only and is not a legally binding contract.  It is subject to errors and omissions in availability, pricing and terms, and is subject to withdrawal without notice.\u0022\u003C\/b\u003E\n\u003Cp\u003E\n\u003Cb\u003EPLEASE NOTE:\u003C\/b\u003E  You have the option of declining travel Insurance by entering the Promo Code, \u003Cfont color=\u0027blue\u0027\u003E\u003Cb\u003EDeclineCSA\u003C\/b\u003E\u003C\/font\u003E in the \u0022Promo Code\u0022 Field below.",
        "format": "html",
        "source": "DV12",
        "engine": "weblink"
      },
      {
        "name": "Reservation Contract",
        "termsText": "Reservation Contract.  This area has room for numerous paragraphs that are meant to highlight the terms of your rental contract.  It is \u003CB\u003ETHE\u003C\/B\u003E area to be placing the entire contract.\u003Cp\u003EIt is also the place where you could place a disclaimer, such as \u0022This act constitutes a rental agreement only and is not a legally binding contract.  It is subject to errors and omissions in availability, pricing and terms, and is subject to withdrawal without notice.\u0022\n\n\u003Cul\u003E\n            \u003Cli\u003EExchange bath towels\u003C\/li\u003E\n            \u003Cli\u003EMake the bed\u003C\/li\u003E\n            \u003Cli\u003EEmpty trash\u003C\/li\u003E\n            \u003Cli\u003ERefresh in-room amenities: soap, shampoo, lotions, dish soap, sponges and paper products.\u003C\/li\u003E\n\u003C\/ul\u003E",
        "format": "html",
        "source": "DV12",
        "engine": "weblink"
      }
    ],
    "paymentTypes": {
      "VISA": true,
      "MC": true,
      "DISC": true,
      "AMEX": true,
      "ACH": true
    },
    "requireCVV": false,
    "totalPrice": 5653.5,
    "chargesSubTotal": 5457.48,
    "chargesGrandTotal": 6020.98,
    "chargesTaxTotal": 563.5
  },
  "conf": "7074",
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
### Tag Manager Resources

 - https://developers.google.com/tag-manager/devguide
 - https://support.google.com/tagmanager/answer/6107169?hl=en