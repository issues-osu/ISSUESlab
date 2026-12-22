---
title: "Tutorials"
subtitle: "Step-by-step guides for data analysis and research methods"
summary: "Learn how to work with large datasets, legal databases, and advanced analytical techniques through our comprehensive tutorials."
weight: 20
---

## Course Websites & Teaching

### [SW 8409: Statistics for Social Work Research (Spring 2027)](https://issues-osu.github.io/statsii-spring2027/)

**Doctoral & Graduate Social Work Statistics — The Ohio State University College of Social Work**

Taught by Dr. Gia Elise Barboza-Salerno (Tuesdays, 10:00 AM–12:45 PM, Stillman Hall 444; January 11 – April 26, 2027). Includes:

- Interactive RevealJS lecture decks (Simple & Multiple Linear Regression, Effect Sizes & Diagnostics, Dummy Variables & Interactions, Logistic Regression, Mediation & Suppression, Moderation & Johnson-Neyman, Exploratory Factor Analysis, Latent Class Analysis, and Network Science)
- Step-by-step R Markdown (`.Rmd`) weekly labs built for students brand new to R
- 15 real, de-identified community, child welfare, climate justice, violence, mental health, and overdose datasets
- Dedicated module on AI & Machine Learning in Social Work Research

[Open SW 8409 (Spring 2027) Course Website →](https://issues-osu.github.io/statsii-spring2027/)

---

## Data Analysis Tutorials

Our lab has developed comprehensive tutorials to help researchers work with complex datasets and analytical tools. These step-by-step guides include code examples, best practices, and real-world applications.

---

### [PostgreSQL Tutorial for Analyzing HMDA Data](postgresql-hmda-tutorial/)

**From Big Data to Borrowing Bias**

Learn how to download, import, and analyze Home Mortgage Disclosure Act (HMDA) data using PostgreSQL. This tutorial covers:

- Downloading 12M+ mortgage lending records
- Importing pipe-delimited data into PostgreSQL
- Filtering and querying large datasets
- Spatial analysis of lending patterns
- Examining racial disparities in mortgage lending

**Topics**: Mortgage lending discrimination, redlining, spatial analysis, PostgreSQL, big data

[View Tutorial →](postgresql-hmda-tutorial/)

---

### [CourtListener API Tutorial for Caselaw Analysis](courtlistener-tutorial/)

**Analyzing Legal Opinions in R**

Learn how to use the Free Law Project's CourtListener API to search, download, and analyze legal opinions. This tutorial includes:

- Searching for cases using the CourtListener API
- Downloading case text and metadata in R
- Working with JSON data structures
- Visualizing case trends over time
- Best practices for API rate limiting

**Topics**: Legal data analysis, API integration, R programming, text analysis, ICWA cases

[View Tutorial →](courtlistener-tutorial/)

---

## Coding Resources

Explore our code examples and workflows for spatial analysis and mapping:

---

### [Mapping the Social Determinants of Health](sdoh/)

**Mapping Food & Housing Insecurity with CDC PLACES**

Learn how to download CDC PLACES data via Socrata API, join to census tracts, and create choropleth maps. This example covers:

- Querying CDC PLACES data using Socrata API
- Downloading census tract geometries with tigris
- Joining spatial and attribute data
- Mean-imputation for missing values
- Creating maps and exporting GeoJSON

**Topics**: CDC PLACES, social determinants of health, food insecurity, housing insecurity, R, GIS

[View Example →](sdoh/)

---

### [Mapping Spatial Accessibility to Opioid Treatment Centers](spatial_access/)

**Analyzing Access to Substance Use Treatment**

Learn how to calculate spatial accessibility to opioid treatment centers using network analysis. This example demonstrates:

- Geocoding treatment facility locations
- Building transportation networks
- Calculating travel times and service areas
- Identifying treatment deserts
- Visualizing accessibility patterns

**Topics**: Spatial accessibility, opioid treatment, network analysis, healthcare access, R, GIS

[View Example →](spatial_access/)

---

## Additional Resources

- [Datasets](/resources/datasets/) - Curated list of public datasets for social science research
- [Code Repository](https://github.com/issues-osu) - GitHub repository with analysis scripts and tools
- [Publications](/publication/) - Our research publications with code and data

---

## Contributing

Have suggestions for new tutorials or found an error? Please [submit an issue](https://github.com/issues-osu/issues) or contact us.
