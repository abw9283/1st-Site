---
title: "Assignment 3"
last_modified_at: 2026-10-02T12:00:00-05:00
tags:
  - static sites
  - interactive map
  - F26
---

For this assignment, I chose the 1980 California Solar Business Directory because it offers an insight into California’s solar industry at a time when renewable energy was becoming increasingly prominent. The directory records more than 50,000 solar installations across the state and approximately 128 solar housing developments. I found this particularly interesting because I had previously assumed that solar energy was a relatively recent development, becoming widespread mainly in the early 2000s. However, the directory challenged this assumption, revealing that solar technology and efforts to commercialise it were already considerably established by 1980.

The directory covers a range of topics, including solar energy applications and their benefits, programmes supporting the industry, and financing options for installations. It also provides information about individual solar housing developments, a map showing their geographical distribution, and a business directory listing manufacturers, distributors, installers, consultants and information services.

The directory states that listings were based on information supplied by companies with California business addresses, suggesting that businesses voluntarily provided their details for commercial purposes. However, they may not have anticipated their information being digitised, processed using AI or displayed on interactive maps decades later. While I consider academic reuse reasonable given the directory’s original purpose, it is important to acknowledge its historical context and avoid presenting the resulting maps as a record of businesses still operating today.

To investigate the potential of LLM assisted spatial data extraction, I selected two sections of the directory. The first covered solar housing developments on pages 26–34. I used the original map, which illustrated the distribution of developments across California, as a reference against which to compare maps generated from datasets extracted by Claude, ChatGPT and Google Gemini. Each model was used to identify the same 128 developments and their associated locations.

The second section covered the alphabetical business listings under the letter ‘S’, spanning pages 94–114. I chose this section because I expected many businesses to have names containing terms such as ‘Solar’ or ‘Sun’, making it a useful sample for testing whether LLMs could identify relevant companies and extract their corresponding addresses. Using Claude, I created a dataset containing business names and contact information.

The two sections presented quite different challenges. While the solar housing developments were relatively straightforward to identify, extracting business information proved considerably more difficult. Some of the scanned pages had obscured text near the binding, making parts of the listings unreadable. Although I could sometimes infer missing words from the surrounding context, reconstructing street numbers and road names was much harder. Of the 324 business entries I worked with, approximately 66 contained incomplete or unreadable information. This highlighted how strongly the quality of the original source can influence the reliability of an extracted dataset.


<img src="{{ '/assets/images/k.jpeg' | relative_url }}"
     alt="Solar housing developments map"
     style="width: 50%; height: auto; display: block; margin: 0 auto;">
<p style="font-size: 0.85em; font-style: italic;">
  Figure 1. Original geographical representation of solar housing developments in the 1980 California Solar Business Directory.
</p>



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


