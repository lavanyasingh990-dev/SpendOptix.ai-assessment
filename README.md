# SpendOptix.ai — Junior Product Manager Take-Home Submission

## Executive Summary & AI Usage Disclosure

This document presents my analysis and proposed product approach for the SpendOptix.ai Junior Product Manager take-home assignment.

AI tools were used to support the analysis, organize the findings, structure the product strategy, and improve the clarity of the final submission. The observations, reasoning, and recommendations have been reviewed as part of the submission.

---

## 1. Task 1: Top 5 Data Issues & Ranking

After reviewing the dataset, I identified five major issues that could affect how media planners understand and use the inventory data. I have ranked them based on their potential impact on data accuracy, campaign planning, and user trust.

**1. Duplicate Publisher Entries**

Some publishers, such as NDTV (`ndtv.com`, `ndtv.in`, and the NDTV app) and Dainik Bhaskar (`bhaskar.com` and its app), appear as separate entries in the dataset.

This creates a fragmented view of the same publisher's inventory. Media planners may have to manually combine the data to understand the publisher's overall reach and pricing, which can lead to incorrect budget allocation.

**2. Inconsistent Publisher Names and Platform Categories**

The dataset uses different naming formats for publishers. For example, some entries use website URLs like `facebook.com`, while others use brand names like `Netflix`.

There are also inconsistencies in the environment field, such as combining values like "App" and "OTT" into a single category. This makes filtering and comparing inventory more difficult.

**3. Inconsistent Language Information**

Language details are not recorded in a standard format. For example, some entries use "Hindi, English", others use "+ Hindi", while some simply mention "Multilingual".

This makes it difficult for media planners to identify inventory that matches a specific language requirement, especially when planning regional campaigns.

**4. Mismatch Between Environment and Media Type**

Some publishers have inconsistent environment and media type classifications across different entries.

For example, Way2News appears as a standard App in one entry and as Mobile OTT/Video in another. This could create confusion about the actual inventory and ad formats available on the platform.

**5. Inconsistent Metric Definitions**

Pricing and reach-related metrics, such as Floor CPM and audience reach, do not appear to follow a clearly standardized structure across all supply sources.

Without consistent definitions and currency validation, media planners may find it difficult to compare inventory accurately and estimate campaign costs.

### Assumptions for the Cleaned Dataset

For cleaning and organizing the dataset, I would use the parent publisher or company as the primary identifier wherever possible.

Websites and apps belonging to the same publisher would be grouped under one publisher entity. However, their individual properties and environments would remain separately identifiable.

For example, Web, Mobile App, and CTV inventory would be maintained as separate entries under the same publisher.

Language information would also be standardized to make filtering and comparison easier.

---

## 2. Task 2: Row Verification

I reviewed the three specified rows to understand whether the publisher information and inventory details were represented correctly.

**Row 1: JioHotstar (Mobile OTT)**

The entry identifies JioHotstar as a Mobile OTT property. Its programmatic advertising availability should be checked against its app-ads.txt file and relevant app store information.

One issue I noticed is that the entry combines different environments and multiple languages. Keeping these details together makes it difficult for media planners to understand the exact inventory available.

I would recommend separating the relevant environments and maintaining individual language tags wherever the underlying data supports them.

**Row 3: Facebook (Web)**

The entry identifies `facebook.com` under the Web environment.

The main issue is that Web and Mobile Web are grouped together as "Web/mWeb". Although they are related, keeping them separate would help planners understand the inventory and compare performance across different environments more accurately.

I would recommend maintaining separate classifications for Web and Mobile Web.

**Row 7: Dainik Bhaskar (App)**

The Dainik Bhaskar app is listed separately from its website (`bhaskar.com`).

The main issue here is the lack of a unified publisher view. A media planner looking at the dataset may not immediately recognize that both entries belong to the same publisher.

I would recommend grouping both under a common publisher identity while keeping their individual properties and environments separate.

---

## 3. Task 3: Product Strategy

**Target Query:** Hindi News | Mobile | Uttar Pradesh | Women aged 25–34 | Floor CPM below ₹100

### Proposed Console Experience

For this search, I would design the console to display a filtered and organized list of publishers that match the campaign requirements.

The goal is to help media planners quickly identify suitable inventory without having to manually go through multiple entries.

**1. Inventory View**

The console would display a unified inventory table with the following information:

- Publisher name
- Platform environment (Mobile App or Mobile Web)
- Content category and language
- Audience match (Women aged 25–34)
- Reach within Uttar Pradesh
- Floor CPM

**2. Filtering and Sorting**

The results would automatically apply the user's search requirements:

- Language: Hindi
- Category: News
- Platform: Mobile
- Location: Uttar Pradesh
- Gender: Female
- Age group: 25–34
- Floor CPM: Below ₹100

I would sort the matching publishers by estimated reach in Uttar Pradesh, from highest to lowest, so planners can first evaluate publishers with greater potential regional reach.

**3. Displaying Results**

Each publisher would appear as a separate row, with its relevant inventory and audience information clearly displayed.

This would allow media planners to compare publishers based on audience relevance, regional reach, and pricing before making a campaign decision.

### Required Data Fields

To support this experience, I would consider the following fields important:

**1. Publisher Information**
- Unified publisher name
- Unique publisher or entity ID
- Individual website or app identifier

**2. Platform Information**
- Environment (Mobile App, Mobile Web, CTV, etc.)
- Media type and available ad formats

**3. Content Information**
- Primary content category (News, Entertainment, Sports, etc.)
- Language or languages supported

**4. Geographic Information**
- State-level audience reach
- Percentage of audience from Uttar Pradesh

**5. Audience Demographics**
- Gender-wise audience distribution
- Age-group distribution
- Percentage of female users aged 25–34

**6. Pricing and Activation Information**
- Floor CPM in INR
- Programmatic deal availability
- Inventory or activation status

### Expected Outcome

The proposed experience would make inventory discovery simpler and more reliable for media planners.

By improving publisher identification, standardizing data, and providing relevant audience and pricing information, the console would help users compare inventory more easily and make better-informed campaign planning decisions.
