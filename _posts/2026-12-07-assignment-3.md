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

<img src="{{ '/assets/images/r.jpeg' | relative_url }}"
     alt="Solar housing developments map"
     style="width: 50%; height: auto; display: block; margin: 0 auto;">
<p style="font-size: 0.75em; font-style: italic;">
  Figure 1. Unclear addresses and names on the right hand side of the page
</p>

In comparison, I found the solar housing section much easier to process. The directory already included a map showing the geographical distribution of the developments, alongside information about individual projects. This gave me an opportunity to compare the geographical outputs of the three LLMs against an existing representation.

<img src="{{ '/assets/images/k.jpeg' | relative_url }}"
     alt="Solar housing developments map"
     style="width: 50%; height: auto; display: block; margin: 0 auto;">
<p style="font-size: 0.75em; font-style: italic;">
  Figure 2. Original geographical representation of solar housing developments in the 1980 California Solar Business Directory.
</p>

For the extraction process, I experimented with Claude, ChatGPT and Google Gemini. I initially uploaded screenshots of the business listings to Claude and asked it to extract business names, addresses and telephone numbers into a structured dataset. I then provided an example of the address format required by PostiCloud and asked Claude to standardise the extracted addresses for geocoding. My intention was to minimise formatting inconsistencies before transferring the information into mapping software.

I adapted the process slightly for the other two models. Since the free version of ChatGPT limited the number of individual uploads, I combined the screenshots into a single PDF and asked it to generate a CSV file containing the addresses. I supplied the same document and a similar prompt to Gemini to make the outputs more comparable. I also used all three models to extract the solar housing development locations and organise them into datasets for interactive mapping.

My approach relates to Stewart and Sinha’s (2025) research into extracting structured information from unstructured historical documents. Their study of US Department of Agriculture Plant Inventory books demonstrates how irregular layouts, inconsistent terminology and poor-quality source material complicate automated extraction. They combine optical character recognition, custom segmentation rules and LLM prompting to address these issues. Although my workflow was less technically elaborate, I encountered similar difficulties, particularly when dealing with incomplete scans and deciding how to handle missing information.

<div style="width:100%; height:70vh;">
  <iframe
    src="{{ '/assets/Maps/gemini_map.html' | relative_url }}"
    style="width:100%; height:100%; border:0;"
    loading="lazy">
  </iframe>
</div>
<p style="font-size: 0.75em; font-style: italic;">
 Map 1. Map generated using dataset created by Google Gemini. 
</p>


<div style="width:100%; height:70vh;">
  <iframe
    src="{{ '/assets/Maps/claude map.html' | relative_url }}"
    style="width:100%; height:100%; border:0;"
    loading="lazy">
  </iframe>
</div>
<p style="font-size: 0.75em; font-style: italic;">
 Map 2. Map generated using dataset created by Claude. 
</p>


<div style="width:100%; height:70vh;">
  <iframe
    src="{{ '/assets/Maps/chatgpt_map.html' | relative_url }}"
    style="width:100%; height:100%; border:0;"
    loading="lazy">
  </iframe>
</div>
<p style="font-size: 0.75em; font-style: italic;">
 Map 3. Map generated using dataset created by ChatGPT. 
</p>

When comparing the three generated maps with the original in Figure 2, I found that all three reproduced the general geographical distribution of the housing developments reasonably well. However, I identified one misplaced location in both datasets created by ChatGPT and Google Gemini. Surprisingly the entry concerned in both datasets was 'Buckmaster Industries, whose office address was P.O. Box 730, Sunnymead, CA 92388', and whose associated project was 'Blue Skies Radiant Homes'. This exposed an important distinction between extracting a company's address and identifying the actual location of its project. An organisation's postal address does not necessarily correspond to the geographical location of a housing development. Although the maps appeared broadly similar, this discrepancy demonstrated that visual similarity alone is not sufficient to establish the accuracy of individual records.

I encountered more significant problems during the second experiment, when I attempted to geocode the business addresses. Although providing Claude with an example improved the consistency of the formatting, it could not resolve information that was missing from the original scans. In some cases, the model appeared to fill in gaps rather than preserve uncertainty. For example, one address appeared as ‘17…3 San Andres Street, #1’, with the missing digit impossible to identify from the scan. Instead of flagging the address as incomplete, Claude returned ‘San Andres Street, Santa Barbara, CA’ for geocoding. This allowed the mapping software to generate a location, but there was no guarantee that it represented the correct business premises. I realised that an address producing a geographical point is not necessarily an accurate address.



<div style="width:100%; height:70vh;">
  <iframe
    src="{{ '/assets/Maps/Map 1.html' | relative_url }}"
    style="width:100%; height:100%; border:0;"
    loading="lazy">
  </iframe>
</div>
<p style="font-size: 0.75em; font-style: italic;">
 Map 4. Business locations beginning with 'S', mapped using standardised geocodable addresses. 
</p>


<div style="width:100%; height:70vh;">
  <iframe
    src="{{ '/assets/Maps/Map 2.html' | relative_url }}"
    style="width:100%; height:100%; border:0;"
    loading="lazy">
  </iframe>
</div>
<p style="font-size: 0.75em; font-style: italic;">
Map 5. Business locations beginning with 'S', mapped using raw addresses extracted from the directory by Claude    
</p>

The difference between the two business maps was particularly noticeable. When I used the raw addresses, several points appeared outside California, including in Australia and South Africa, despite the businesses being listed with California addresses. This suggested that the geocoding software was interpreting ambiguous or inconsistently formatted text as locations elsewhere. After standardising the addresses, the results showed a much stronger concentration in California. However, some errors remained: ‘1401 East Fourth, Ontario, CA’ and ‘Cardiff, CA’ still appeared in Canada. This demonstrated that standardising addresses improved the geographical results but did not guarantee accuracy. I therefore had to treat unusual points as potential errors and investigate them rather than assume that successful geocoding meant a correct result.

My workflow was also affected by technical limitations. While using PostiCloud, the website repeatedly stopped responding and returned errors when I attempted to locate addresses. After troubleshooting with Claude, I was advised to move the process to RStudio on my computer, as the problem might have been related to website traffic or platform limitations. Having to change platforms interrupted the workflow, but it also made me aware that automated extraction depends on more than the capabilities of an LLM. The reliability and compatibility of the tools used to process its output are equally important.

These experiences reinforced one of the central arguments in Stewart and Sinha’s (2025) research: LLMs can make historical data extraction more efficient, but their outputs still require human assessment. In my own work, the models significantly reduced the time needed to turn printed information into structured CSV files. However, I still needed to identify incomplete addresses, question information that the models had inferred and inspect the resulting maps for misplaced points. Rather than replacing the need for human involvement, the technology shifted my attention towards checking and interpreting the extracted information.

I also recognised some limitations in my comparison of the three models. Repeating a prompt does not necessarily produce identical results, and proprietary models provide limited transparency about their versions and internal processes. Furthermore, my experiment was not fully controlled: the prompts and upload conditions were not identical in every instance, while the final maps were also influenced by address formatting and the geocoding software. I therefore cannot conclude that one model is universally more accurate than the others. For the solar housing task, all three produced broadly similar geographical distributions, although I identified a discrepancy in the ChatGPT dataset when comparing it with the original map.

Overall, this assignment gave me a better understanding of both the opportunities and limitations of using LLMs to transform historical printed sources into spatial datasets. The business directory demonstrated how poor-quality scans, incomplete addresses and inconsistent formatting can produce misleading geographical results. In contrast, the solar housing section provided a more straightforward extraction task and allowed me to assess the three models against an existing geographical reference.

The most valuable aspect of using LLMs was the time they saved when converting printed information into structured datasets. However, I learned that successful data extraction and geographical accuracy are two different things. A correctly formatted CSV does not guarantee that its contents are accurate, just as an interactive map does not automatically provide a reliable representation of the historical source. Ultimately, this project showed me the importance of combining automated extraction with human verification, recording uncertainty rather than allowing missing information to be inferred, and checking visualisations against the original material wherever possible.

READY FOR GRADING
