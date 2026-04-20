Build this like a GBP intelligence pipeline, not like a one-off audit tool.

GOAL

For each phone store / repair shop GBP, produce:
1. category and subcategory fit score
2. profile completeness score
3. photo / video coverage score
4. review keyword and service coverage score
5. local competitive positioning score
6. specific next actions ranked by likely impact

WHAT YOU ARE REALLY BUILDING

You are building an internal "GBP QA + opportunity engine" with four layers:

Layer 1: Source ingestion
- Pull first-party GBP data for locations you manage
- Pull public Maps / Places data for the business and nearby competitors
- Store historical snapshots so you can compare before vs after

Layer 2: Normalization
- Convert every listing into one common schema
- Normalize categories, services, attributes, media counts, review text, ratings, hours, site links, post activity, etc.

Layer 3: Scoring
- Score each location against your own ideal profile template for its business model
- Example templates:
  - repair-first shop
  - buy/sell + repair shop
  - accessories-heavy phone store
  - carrier / prepaid-heavy store
  - used electronics / device reseller

Layer 4: Action engine
- Turn weak spots into prioritized recommendations
- Example:
  - "Missing 2 highly relevant secondary categories"
  - "No owner videos"
  - "Too few exterior photos"
  - "Review corpus under-indexes for battery, screen, trade-in"
  - "Competitors nearby are showing stronger type alignment for phone_repair_service"

WHAT GOOGLE NOW MAKES MORE INTERESTING

The new Places stack matters because Google now has expanded Place Types and has added about 180 new place types in Places Insights, while the Places API documentation describes place types as categorical labels that can be returned in Place Details, Text Search, Nearby Search, and Autocomplete. The Places UI Kit is also now available as an experimental pre-GA component set that can render place details and place lists with Google-powered UI. :contentReference[oaicite:0]{index=0}

That means your opportunity is not just "is the GBP filled out?" It is "is this business being understood correctly by Google relative to all the nearby alternatives?" That is the angle to build around. :contentReference[oaicite:1]{index=1}

RECOMMENDED STACK

Backend
- Cloud Run for API + jobs
- Cloud Scheduler for nightly / weekly refresh
- Pub/Sub for fan-out jobs
- Python or TypeScript
- BigQuery for historical analytics
- Cloud SQL Postgres if you want transactional app state
- Cloud Storage for media metadata snapshots / exported reports
- Vertex AI or a small LLM step only for summarization, not for core scoring

Frontend
- Next.js or Astro admin app
- Optional internal dashboard first
- Later: client-facing portal per shop or per agency account

Auth
- Google OAuth for agency admins
- Store OAuth refresh tokens securely in Secret Manager
- Service account only where Google allows it, but GBP user-linked OAuth will still matter

APIS YOU SHOULD USE

1. Google Business Profile APIs
Use these for the locations you manage.
You can get location information, categories, reviews, posts, media, and performance data through the Business Profile APIs and related resources. The docs also note that if your Business Profile Performance API quota shows 0, you may need to request access. :contentReference[oaicite:2]{index=2}

Core data to pull:
- accounts / locations
- primary category
- additional categories
- business info fields
- services if available
- reviews
- media
- posts
- performance metrics

2. Places API / Places API New
Use this for:
- competitor discovery
- nearby category scans
- place type comparisons
- additional place details signals
- map-based market context

3. Places Insights
Use this if you want market-level intelligence such as counts / filters by place type and area-level comparison opportunities. The release notes show the March 2026 addition of 180 new supported place types. :contentReference[oaicite:3]{index=3}

4. Places UI Kit
Not required for the scoring engine, but useful if you later build a slick client dashboard showing nearby places and type comparisons on a map. Google documents it as a lower-cost, prebuilt UI layer for place details, place lists, and autocomplete. :contentReference[oaicite:4]{index=4}

DATA MODEL YOU SHOULD STORE

Create these tables.

agency_accounts
- id
- name
- google_account_id
- created_at

locations
- id
- agency_account_id
- google_location_name
- place_id
- store_name
- lat
- lng
- website
- phone
- primary_category_id
- primary_category_name
- verification_status
- latest_snapshot_at

location_category_snapshots
- location_id
- snapshot_date
- primary_category_id
- primary_category_name
- additional_categories_json
- inferred_place_types_json
- category_fit_score

location_profile_snapshots
- location_id
- snapshot_date
- hours_present
- description_present
- website_present
- appointment_link_present
- attributes_json
- services_json
- profile_completeness_score

location_media_snapshots
- location_id
- snapshot_date
- total_owner_photos
- total_customer_photos
- total_videos
- exterior_count
- interior_count
- team_count
- product_count
- workbench_count
- before_after_count
- stale_media_count
- media_coverage_score

location_review_snapshots
- location_id
- snapshot_date
- review_count
- avg_rating
- recent_90d_review_count
- owner_reply_rate
- service_keyword_counts_json
- sentiment_by_topic_json
- review_coverage_score

location_performance_snapshots
- location_id
- snapshot_date
- calls
- website_clicks
- direction_requests
- branded_searches
- discovery_searches
- performance_score

competitor_snapshots
- subject_location_id
- snapshot_date
- competitor_place_id
- competitor_name
- distance_meters
- primary_type
- types_json
- rating
- review_count
- category_overlap_score
- media_visible_score
- competitor_rank_bucket

recommendations
- id
- location_id
- snapshot_date
- recommendation_type
- severity
- impact_estimate
- title
- body
- status

HOW TO SCORE A PHONE STORE / REPAIR SHOP

Build a weighted score from 0 to 100.

1. Category fit score, 25 points
What you want to answer:
- Is the primary category correct?
- Are the secondary categories aligned with the actual business model?
- Is Google likely understanding this as repair, retail, used devices, accessories, or some muddled blend?

Example approach:
- define your ideal category sets by shop archetype
- compare actual categories to ideal allowed categories
- compare public place types returned from Places to expected business type
- penalize weak or generic category choices

Example archetype: repair + resale
Expected strongest matches might include:
- mobile phone repair shop
- cell phone store
- electronics store
- used phone store
- screen repair service if applicable
You will need to verify the exact category labels Google currently allows via the categories service rather than hard-coding names forever. The categories service returns business categories and supports searching by category name prefix. :contentReference[oaicite:5]{index=5}

2. Profile completeness score, 15 points
Check:
- primary category present
- secondary categories present
- hours present
- special hours present
- website link
- phone
- business description
- service menus where relevant
- attributes
- appointment / action links where relevant

3. Media coverage score, 20 points
Do not just count photos. Count useful media classes.

For repair shops, score for:
- exterior storefront
- interior counter / showroom
- repair bench / technician proof
- team / owner trust photos
- inventory / accessories
- before / after repair proof
- short videos
- freshness in last 90 / 180 days

GBP media endpoints let you list location media, and customer-contributed media can also be listed separately. Media items include a location association that ties them to categories such as EXTERIOR. :contentReference[oaicite:6]{index=6}

4. Review coverage score, 20 points
This is huge for your niche.

Extract from reviews:
- screen repair
- battery replacement
- charging port
- camera repair
- trade-in
- buyback
- accessories
- fast service
- same day
- fair price
- unlocked phone
- honest
- warranty
- data transfer

Then score:
- total review count
- recency
- owner reply rate
- service keyword diversity
- topic depth relative to business type

Use review APIs for owned locations and Places / visible review snippets only where allowed for public data handling. The GBP APIs provide review listing, review get, batchGetReviews, and reply update methods for verified locations. :contentReference[oaicite:7]{index=7}

5. Competitive context score, 20 points
For each managed location:
- find top nearby competitors by text search and nearby search
- cluster by relevant types
- compare review count, rating, visible media richness, and type alignment
- estimate "you are underbuilt vs market" or "you lead this market already"

This is where the new place types get useful. If Google is exposing more granular type filters and labels, you can benchmark whether a store is getting grouped into the right commercial bucket. :contentReference[oaicite:8]{index=8}

HOW TO GENERATE ACTIONABLE RECOMMENDATIONS

Do not output vague advice like "add more photos."

Output:
- exact issue
- why it matters
- what to do next
- priority
- estimated impact
- evidence

Example recommendation objects:

[HIGH]
Missing category depth
Primary category is acceptable, but this location is missing 2 secondary categories commonly present in top nearby peers. Add categories that match repair + resale behavior after validating eligibility in GBP.

[HIGH]
Weak trust media
Only 1 owner-uploaded exterior photo and 0 videos. Competitor median within 5 miles is 9 owner photos and 2 videos.

[MEDIUM]
Review topic gap
This store has 132 reviews, but less than 4% mention screen repair and 0 mention battery replacement. For a repair-first location, this weakens service relevance.

[MEDIUM]
No recent asset freshness
No owner-uploaded media in 180+ days. Schedule monthly photo and quarterly short video uploads.

[LOW]
Reply discipline
Only 41% of reviews have owner replies in the last 6 months.

SCORING LOGIC EXAMPLE

Use a rules engine first.
Do not start with AI scoring.

Example pseudo-weights:

score_total =
  category_fit * 0.25 +
  profile_completeness * 0.15 +
  media_coverage * 0.20 +
  review_coverage * 0.20 +
  competitive_context * 0.20

Then derive grade:
- 90 to 100 = A
- 80 to 89 = B
- 70 to 79 = C
- 60 to 69 = D
- below 60 = urgent

Add confidence:
- high confidence if first-party data coverage is strong
- medium if competitor scan is partial
- low if location lacks connected GBP access

MVP BUILD ORDER

Phase 1: Internal proof
Build for 10 to 20 locations first.
Do:
- OAuth to connect GBP accounts
- ingest location, category, media, reviews, performance
- basic scoring
- CSV export
- one-page summary per location

Phase 2: Competitive layer
Add:
- Places nearby search around each shop
- competitor comparison
- local market percentile
- category / type alignment

Phase 3: Recommendation engine
Add:
- rules-based actions
- monthly monitoring
- before / after tracking
- email summary for clients

Phase 4: Client-facing product
Add:
- agency dashboard
- per-location trend charts
- "top opportunities this month"
- upload checklist for staff
- optional suggested reply / suggested photo plan / suggested post ideas

IMPORTANT LIMITS / CAVEATS

1. Do not assume every GBP field is available from every API family.
Google splits functionality across Business Profile APIs and Places APIs, and some older surfaces have sunset / migration notes. Google also notes that some Performance API usage now belongs in the Business Profile Performance API and that quota access may require approval. :contentReference[oaicite:9]{index=9}

2. Do not assume "place types" and GBP categories are the same thing.
Treat them as related but different.
- GBP categories = business-selected / Google-approved business categories
- Place types = Google place classification used in Places responses
This distinction matters to your scoring model. :contentReference[oaicite:10]{index=10}

3. Do not let AI invent category advice.
Always validate proposed category changes against the live categories endpoint before presenting them. :contentReference[oaicite:11]{index=11}

4. Do not build this around screenshots.
Build around API data first.
Only add screenshot capture later for visual QA.

5. Video analysis should be simple at first.
Start with:
- count
- freshness
- duration if available
- owner vs customer
Do not start with computer vision unless you already have the basics working.

SMART FEATURE IDEAS FOR YOUR NICHE

These are the features phone stores and repair shops would actually care about:

1. "Repair Relevance Score"
How strongly the GBP signals repair intent

2. "Resale Relevance Score"
How strongly it signals buy / sell / used device intent

3. "Trust Media Score"
Does the profile visually look like a legitimate modern shop

4. "Service Coverage Gap"
Which core services are absent from reviews and content

5. "Category Opportunity"
Which valid additional categories are common among better-performing nearby peers

6. "Freshness Alert"
No media, posts, or review momentum lately

7. "Competitor Leapfrogging Alert"
Nearby rival added many reviews or media and is now outpacing this location

EXAMPLE DAILY / WEEKLY JOB FLOW

Nightly:
- sync owned GBP locations
- update reviews
- update media metadata
- update performance metrics
- recalculate scores

Weekly:
- rerun nearby competitor scan
- rerun place type comparison
- rerank recommendations
- send report

Monthly:
- compare current month vs prior month
- identify wins, losses, stagnation
- export shareable client summary

SAMPLE OUTPUT FOR EACH STORE

Store: JJ Wireless Repair Phoenix
Overall: 74 / 100
Grade: C
Top opportunities:
1. Add 2 valid secondary categories
2. Upload 6 new owner photos, including 2 exterior, 2 interior, 2 repair bench
3. Increase review topic depth for battery and charging port repairs
4. Reply to the 18 unreplied recent reviews
5. Add one short technician video this month

Evidence:
- 0 owner videos
- only 3 owner photos in last 180 days
- top 5 nearby repair peers average 11 owner photos and 1.8 videos
- review corpus strongly mentions "fast" and "friendly" but weakly mentions specific repair services

HOW I WOULD BUILD V1 IN PRACTICE

1. Create one GCP project for the app
2. Enable:
   - Business Profile APIs needed
   - Places API / Places API New
   - Places UI Kit only if you want the dashboard experience
3. Build OAuth connection flow
4. Pull all managed locations nightly
5. Save raw JSON snapshots before normalization
6. Normalize into BigQuery tables
7. Create a rules engine in Python
8. Build one dashboard page:
   - list all stores
   - sort by score
   - filter by weak area
   - click store to see exact recommendations
9. Export PDF / CSV / email summary later

BEST PRACTICAL START

Do not start by trying to score all 100+ stores perfectly.

Start with this exact MVP:
- connect 10 stores
- fetch categories, reviews, media, performance
- create 5 scores only
- compare each store to top 10 nearby competitors
- output top 3 actions per store

If that works, expand to all 100+.

BOTTOM LINE

Yes, this is very buildable.

The winning version is not "GBP checker."
It is:
"local search positioning intelligence for phone stores and repair shops."

That is much more valuable, much harder to replace, and fits your niche better.

If I were guiding the build, I would start with:
- BigQuery schema
- OAuth connection flow
- nightly sync worker
- rules engine for score + recommendations
- one internal dashboard

That gets you to usable data fast without overbuilding.