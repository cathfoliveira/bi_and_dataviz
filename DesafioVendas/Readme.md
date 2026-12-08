# Hotmart Sales Analysis | DesafioVendas

Power BI dashboard analyzing a sample of over 1.5 million purchases made on the
Hotmart platform in 2016.

This project is part of a collection of Business Intelligence examples:
https://github.com/cathfoliveira/bi_and_dataviz

The goal is to explore the sales dataset and generate insights that answer
business questions, combining Exploratory Data Analysis (EDA), statistics, and
data visualization with storytelling.

![Hotmart Sales Dashboard](Img_Hotmart_BI.jpg)

## Business Context

Hotmart's business involves three main personas:

- **Producers** — people who create digital products on Hotmart (e.g., language
  courses, recipe ebooks, audiobooks, software).
- **Affiliates** — people who promote producers' products in exchange for a
  sales commission, which varies by product and by affiliate.
- **Buyers** — people who purchase one or more digital products.

A sale is made by an **affiliate** when someone clicks an affiliate link.
Affiliates typically promote these products on social media, videos, ads, etc.

A sale is made by a **producer** when someone accesses the product directly,
without an affiliate intermediating — for example, someone following a producer
on YouTube who enters the producer's official site to buy, or who clicked the
product link without an affiliate code.

## Data Source

The data is stored in a MySQL database, in the `sales_data` table under the
`innodb` schema. Connect using your preferred MySQL client (e.g., MySQL
Workbench).

| Parameter | Value |
|-----------|-------|
| Host | *******|
| Port | ******** |
| Schema | ******** |
| Table | sales_data |

> Connection credentials are intentionally omitted for security.

## About the Data

The dataset is a sample of purchases made on Hotmart in 2016 — more than 1.5
million purchase records. Below is the meaning of each field:

| Field | Description |
|-------|-------------|
| `purchase_id` | Purchase identifier on Hotmart |
| `product_id` | Product identifier on Hotmart |
| `affiliate_id` | Affiliate identifier on Hotmart |
| `producer_id` | Producer identifier on Hotmart |
| `buyer_id` | Buyer identifier on Hotmart |
| `purchase_date` | Date and time the purchase was made |
| `product_creation_date` | Date and time the product was created on Hotmart |
| `product_category` | Product category (e.g., e-book, software, online course, e-tickets) |
| `product_niche` | Market niche (e.g., education, health & wellness, sexuality) |
| `purchase_value` | Purchase value, encoded as the z-score of the real value to preserve confidentiality |
| `affiliate_commission_percentual` | Commission percentage the affiliate receives from the purchase |
| `purchase_device` | Device type used at purchase (Desktop, Mobile, Tablet, or Others) |
| `purchase_origin` | Host of the site the buyer came from before the purchase (e.g., Facebook, YouTube, or another page on the product's official site) |
| `is_origin_page_social_network` | Indicates whether the purchase came from a Facebook, YouTube, Instagram, Pinterest, or Twitter URL |

### Business Rules

- When a purchase is made directly by the producer (no affiliate intermediating),
  `affiliate_commission_percentual` is `0` and `affiliate_id` equals `producer_id`.
- In `purchase_origin`, only the site host is considered. For example, if a buyer
  came from `www.myproduct.com/promotions`, this field returns only
  `www.myproduct.com`.

## Analysis Objectives

The project explores the dataset to generate insights. Some of the guiding
business questions:

- Does Hotmart depend on its largest producers? That is, are the top-selling
  producers responsible for most of the revenue?
- Are there relevant patterns or trends in the data?
- Are there times of year when a particular product category or niche sells
  more?
- If we were to run a Marketing campaign to encourage more people to create
  products in a given niche, which niche would it be?

## Methodology

The analysis emphasizes the thought process behind each conclusion. The key
pillars:

- **Storytelling + Data Visualization** — presenting findings in a clear
  narrative supported by visualizations.
- **Exploratory Data Analysis (EDA)** — understanding the structure,
  distributions, and relationships in the data.
- **Statistics** — applying statistical reasoning to validate observations.

## Files

- `Hotmart - MySQL.pbix` — Power BI report file.
- `Img_Hotmart_BI.jpg` — dashboard preview image.
