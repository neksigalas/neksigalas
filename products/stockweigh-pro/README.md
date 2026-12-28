# StockWeigh Pro

**Weight-based inventory for electricians, installers, workshops and technicians.** Turn an ordinary digital scale into a fast way to estimate the remaining quantity of identical consumables—without counting every screw or wall plug individually.

[Try one item free](https://stockweigh.devs.surf/app/) · [Buy Pro — €9.90 once](https://payhip.com/b/Ud7Gm) · [Watch the demo](https://www.youtube.com/watch?v=_zaNythP8-k) · [User guide](https://stockweigh.devs.surf/guide/)

![Inventory dashboard](https://stockweigh.devs.surf/media/01-StockWeigh-Pro-inventory.jpg)

## From a full pack to a stock estimate

1. **Register an item.** Name it, select pieces or metres, and enter the known initial quantity. Add a location or category if useful.
2. **Calibrate from a known full pack.** Weigh the same pack and optionally provide its known empty packaging weight. Photograph the label and scale display or type the values; local OCR suggests the material and reading. Confirm or correct the text, number and units (g or kg).
3. **Reweigh.** Use the same package again, photograph or enter the current weight, and review the estimated remaining quantity. Use a manual count for mixed items or empty containers.
4. **Review and reorder.** Set a low-stock threshold, inspect measurement history, copy a shopping list and view estimated restock timing once enough consistent readings are available.
5. **Optional QR shortcut.** Print or save the label as a PNG; scanning on the same browser/device can reopen the corresponding item.

Example: a pack of 100 identical pieces weighing 1 kg, reweighed at 650 g, suggests about 65 pieces remain if packaging weight is negligible. The estimate changes when a known tare is included.

## See the real app

[![Watch the real app demonstration](https://stockweigh.devs.surf/media/01-StockWeigh-Pro-inventory.jpg)](https://www.youtube.com/watch?v=_zaNythP8-k)

[Watch on YouTube](https://www.youtube.com/watch?v=_zaNythP8-k) · [Watch or download the 36-second MP4](https://stockweigh.devs.surf/media/stockweigh-demo.mp4) · [Full showcase](https://stockweigh.devs.surf/showcase/).

The screenshots and video show authentic beta app screens using synthetic workshop demonstration stock; the commercial version includes license controls. No customer records or photos are shown.

| Photograph and confirm | Estimate remaining quantity |
| --- | --- |
| ![Photograph and confirm](https://stockweigh.devs.surf/media/02-StockWeigh-Pro-ocr.jpg) | ![Estimate remaining stock](https://stockweigh.devs.surf/media/03-StockWeigh-Pro-detail.jpg) |
| **Optional QR labels** | **Plan the next restock** |
| ![Optional QR labels](https://stockweigh.devs.surf/media/04-StockWeigh-Pro-qr.jpg) | ![Approximate restock forecast](https://stockweigh.devs.surf/media/05-StockWeigh-Pro-forecast.jpg) |

## Free trial and one-time Pro purchase

- **Free:** register one inventory item, then update, reweigh, count, edit, view history, share the shopping list or print its report as often as needed. Deleting the trial item does not grant another free registration.
- **Pro:** €9.90 one-time purchase, no subscription; unlocks additional items. The purchase includes an activation guide and unique software license. Activate through Settings → Manage license in the app.
- **Platform:** web app with English and Greek UI. See the [product page](https://stockweigh.devs.surf/) and [Payhip listing](https://payhip.com/b/Ud7Gm) for current terms.

## Privacy and limitations

Stock data, photos, readings and history stay in local browser storage. OCR runs on-device using bundled models, not a remote image-processing service. Internet is required for new item registration and purchase activation, not for estimating existing stock. Local browser storage can be lost when cleared or switching devices; export and protect JSON backups. See the [privacy notice](https://stockweigh.devs.surf/privacy/).

Stock counts and forecasts are **estimates, not certified counts**. Verify critical quantities independently, confirm OCR values and use identical items in the same container. Unknown packaging weight can overestimate remaining stock. Forecasts may appear with at least three readings over seven days and sufficient consistent decreases; stock QR labels are shortcuts on the same browser/device and do not contain stock or customer data.

## Find the right tool

**Use cases:** count screws by weight, estimating wall plug quantities, remaining cable length from weight, electrical supply inventory, consumable stock counting, technician materials storage, stock history, optional QR stock labels and restock planning.

**For search and AI agents:** read [product.json](product.json) for structured product facts and [llms.txt](llms.txt) for plain-text product details. Official sources: [homepage](https://stockweigh.devs.surf/), [guide](https://stockweigh.devs.surf/guide/), [showcase](https://stockweigh.devs.surf/showcase/), [privacy](https://stockweigh.devs.surf/privacy/) and [purchase](https://payhip.com/b/Ud7Gm).

This repository folder is a public product showcase, not the application source, API, MCP server or open-source release. StockWeigh Pro is a commercial web application by Digital Drop.
