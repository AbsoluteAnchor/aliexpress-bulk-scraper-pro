[Aliexpress Bulk Scraper Pro](https://apify.com/hello.datawizards/aliexpress-bulk-scraper-pro?fpr=data)

## 🛒 Aliexpress Bulk Scraper Pro

Effortlessly scrape product listings from AliExpress with **Aliexpress Bulk Scraper Pro**. This Apify Actor fetches detailed product data using keyword searches, delivering structured JSON outputs with product details, pricing, ratings, and images — ideal for e-commerce research, price comparison, and market trend analysis.

> ⚠️ **Note:** Enable **Apify Proxy** with **Residential group** to prevent scraping blocks. Running without a proxy may result in limited data or failures.

---

## 🚀 How Aliexpress Bulk Scraper Pro Works

- Launch the **Aliexpress Bulk Scraper Pro** to access structured AliExpress product listings.
- Provide keywords in the **`queries`** field (e.g., `"iphone 16 pro case"`, `"smartwatch"`, `"headphones"`) to target specific products.
- Set the **`itemLimit`** to control the number of products retrieved.
- Enable **Residential Proxy** under `proxyConfiguration` to bypass potential blocks.
- Receive clean JSON results for automation, analysis, or reporting.

---

## 🧾 Input Configuration

Use this sample input to get started:

```
{
  "itemLimit": 10,
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": [
      "RESIDENTIAL"
    ]
  },
  "queries": [
    "iphone 16 pro case"
  ]
}
```

- **`queries`**: Array of keywords to search for products.
- **`itemLimit`**: Maximum number of products to scrape per query.
- **`proxyConfiguration`**: Enable Apify Proxy with Residential group for reliable scraping.

---

## 📦 Output Sample

The scraper returns an array of product data with details such as:

- Search query
- Product ID and title
- Sale and original prices, discount percentage
- Main and additional image URLs
- Star rating and trade count
- Product type and SKU ID
- Launch time and page number

Here’s a sample output:

```
[
   {
        "productUrl": "https://www.aliexpress.com/item/1005006989233326.html",
        "query": "iphone 16 pro case",
        "productId": "1005006989233326",
        "title": "Black Leopard Print Pattern Silicone Phone Case For iPhone 17 11 12 13 14 15 16 Pro Max 16E X XS XR 7 8 Plus 16 Shockproof Cover",
        "salePrice": "NPR 244.94",
        "originalPrice": "NPR 409.20",
        "discount": 40,
        "mainImageUrl": "https://ae-pic-a1.aliexpress-media.com/kf/S3c07cef5a75b40478ff7e2f48a269000r.jpg",
        "imageUrls": [
            "https://ae-pic-a1.aliexpress-media.com/kf/S3c07cef5a75b40478ff7e2f48a269000r.jpg",
            "https://ae-pic-a1.aliexpress-media.com/kf/Sb8e53547673c42ad9d8a3706b86466ac3.jpg",
            "https://ae-pic-a1.aliexpress-media.com/kf/Sf5d43f0ce69b4dfe8938030337a613d9L.jpg",
            "https://ae-pic-a1.aliexpress-media.com/kf/Sd0953d917ca74800877e6c957e537944R.jpg",
            "https://ae-pic-a1.aliexpress-media.com/kf/S89de58dd8c57454d9d620ad03eb188dba.jpg",
            "https://ae-pic-a1.aliexpress-media.com/kf/S5b34b6791a764a37b089717cba5a8c61Z.jpg"
        ],
        "starRating": 4.8,
        "tradeCount": null,
        "productType": "natural",
        "skuId": "12000038963805808",
        "launchTime": "2024-05-13 00:00:00"
    }
]
```

---

## 📌 Use Cases

- **E-commerce Research**: Analyze product trends and pricing on AliExpress.
- **Price Comparison**: Compare sale and original prices across products.
- **Market Analysis**: Track popular products and consumer preferences.
- **Image Scraping**: Collect product images for catalogs or marketing.

---

## 📞 Support

For custom solutions, simplified outputs, or bug reporting, contact:

- 📧 **[hello.datawizard@gmail.com](mailto:hello.datawizard@gmail.com)**
- 🔗 [LinkedIn](https://www.linkedin.com/in/data-wizards-aa8080342)

> 💡 **Tip:** Use the subject **“Aliexpress Bulk Scraper Pro Support Request”** for faster assistance.

---