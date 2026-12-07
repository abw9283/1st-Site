---
title: "Assignment 3"
last_modified_at: 2026-10-02T12:00:00-05:00
tags:
  - static sites
  - interactive map
  - F26
---

For this assignment, I chose the 1980 California Solar Business Directory. It offers an insight into California's solar industry at a time when renewable energy was becoming increasingly prominent. The directory records more than 50,000 solar installations across the state and approximately 128 solar housing developments. I found this interesting because I had assumed solar energy was a relatively recent development, becoming widespread mainly in the early 2000s. The directory challenged this assumption, showing that solar technology and efforts to commercialise it were more established than I expected.

The directory discusses solar energy applications and benefits, programmes supporting the industry, and financing for installations. It also includes information about solar housing developments, a map of their distribution, and a business directory covering manufacturers, distributors, installers, consultants, and information services.

I selected two portions of the directory. The first was the alphabetical business listing for businesses beginning with S, on pages 94 to 114. I expected many companies to use words such as Solar or Sun in their names, making this a useful sample for extracting business names and addresses. The second portion covered solar housing developments on pages 26 to 34. Its map and project information provided a reference for comparing maps generated from datasets extracted by different LLMs.

An important consideration when working with historical sources is whether the information should be extracted, reused and made publicly available. The directory notice states that listings are based on information provided by the respective companies and that inclusion was limited to firms with a California business address. This suggests that businesses supplied their details for a directory intended to promote the solar industry. However, the notice does not establish that they explicitly consented to every possible future use.

The directory includes business names, telephone numbers and addresses. Although originally published for commercial purposes, companies may not have anticipated that decades later their information would be digitised, processed by AI and converted into interactive maps. Public availability does not automatically mean every form of reuse was anticipated. However, the source primarily documents businesses, and its original purpose was to make commercial information accessible. Many telephone numbers and addresses may no longer be operational. I consider academic use reasonable, provided its historical context is acknowledged and the maps are not presented as a directory of businesses still operating today.

The two sections provided different geographical information and different levels of difficulty. The business directory contained company addresses, while the solar housing section identified projects across California. Extracting business information was more challenging. Some scans obscured text close to the binding. Missing words could sometimes be inferred from context, but missing street numbers and road names were harder to reconstruct. Of the 324 business entries I worked with, approximately 66 contained unreadable or incomplete information. This illustrates how the condition of the source affects the dataset.

In contrast, extracting the solar housing development information was relatively straightforward. The directory already provided a map identifying the geographical distribution of the developments, alongside information about individual projects. This made it easier to identify the spatial elements and organise them into a dataset. I used this material to recreate the geographical representation and compare the results produced by the three LLMs.

<img src="{{ '/assets/images/k.jpeg' | relative_url }}"
     alt="Solar housing developments map"
     style="width: 50%; height: auto; display: block; margin: 0 auto;">
<p style="font-size: 0.85em; font-style: italic;">
  Figure 1. Original geographical representation of solar housing developments in the 1980 California Solar Business Directory.
</p>

To automate extraction, I experimented with Claude, ChatGPT and Google Gemini. For the business directory, I uploaded screenshots to Claude and asked it to create a dataset containing business names, addresses and telephone numbers. I then provided an example of the address format required by PostiCloud and asked Claude to convert the extracted addresses into a geocodable format. This was intended to reduce formatting inconsistencies.

For ChatGPT, I combined the screenshots into a single PDF because the free version limited the number of individual uploads. I asked it to create a CSV file containing the addresses and supplied the same document and a similar prompt to Gemini to make the outputs more comparable. I also used all three models to extract the solar project locations and organise them into datasets for interactive maps.
This approach relates to Stewart and Sinha's (2025) research on extracting structured information from unstructured historical documents. Their study of US Department of Agriculture Plant Inventory books combines optical character recognition, custom segmentation rules and LLM prompting. They explain that irregular layouts and inconsistent terminology make historical documents difficult to process. Their method shows that extraction involves preparing the material, specifying fields and checking results. Although my process was less technically elaborate, I encountered similar problems with incomplete scans.

The most noticeable problems appeared when geocoding the business addresses. Providing Claude with an example of the required format improved consistency, but it did not solve missing information. When an address was incomplete, the model sometimes supplied a general location instead of preserving the uncertainty. For example, an original address appeared as '17?3 San Andres Street, #1', where the missing digit could not be read. Rather than flagging it as incomplete, the LLM returned 'San Andres Street, Santa Barbara, CA' for geocoding. This allowed the software to identify a point, but did not establish that it represented the correct business premises. A location can therefore appear plausible on a map while still being inaccurate.

<div style="width:100%; height:70vh;">
  <iframe
    src="{{ '/assets/Maps/Map 1.html' | relative_url }}"
    style="width:100%; height:100%; border:0;"
    loading="lazy">
  </iframe>
</div>
<p style="font-size: 0.85em; font-style: italic;">
 Map 1. Business locations beginning with 'S', mapped using standardised geocodable addresses. 
</p>


<div style="width:100%; height:70vh;">
  <iframe
    src="{{ '/assets/Maps/Map 2.html' | relative_url }}"
    style="width:100%; height:100%; border:0;"
    loading="lazy">
  </iframe>
</div>
<p style="font-size: 0.85em; font-style: italic;">
Map 2. Business locations beginning with 'S', mapped using raw addresses extracted from the directory by Claude    
</p>


