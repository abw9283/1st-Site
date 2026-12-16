
I have never been to New Zealand, even though I spent the first couple of years of my life in its neighbouring country, Australia. However, I grew up playing rugby in school back in Sri Lanka and, like anyone who gets into the sport, I inevitably learned about the New Zealand rugby team, the All Blacks, who have been and continue to be a formidable team in the sport.

As an avid sports fan, over the years I have noticed that the New Zealand cricket team has predominantly consisted of Anglo-New Zealanders, whereas the presence of players with Māori roots and origins is significantly higher in rugby. Along with this, I learned about the traditional war cry, the haka, that the rugby team performs before the start of every game. This was my first exposure to Māori culture.

I do not have extensive knowledge of New Zealand's physical and human geography. However, through rugby and following New Zealand's annual provincial men's rugby union competition, I have developed a general understanding of the different regions and provinces of the country. Through various news articles and other sources, I have also learned that the indigenous Maori community is marginalised and, much like indigenous populations in other Commonwealth countries, continues to face the consequences of colonialism.
With this in mind, I decided to explore New Zealand's GeoNames dataset and map the different Maori communities present today, alongside their access to public education in the form of higher education institutions. I also wanted to explore the availability of sporting infrastructure, particularly rugby facilities, to identify any interesting geographical patterns.

During the initial data analysis, I asked Google Gemini, the LLM I chose for this assignment, to identify information about Maori communities and where they reside. The LLM filtered the data using keyword and toponym matching, scanning all 67,228 records using whole word, case insensitive regular expressions to identify explicit Maori settlement, social and cultural terms. It used the following categories:

1. Meeting houses and tribal centres: Marae (148 matches) and whare (28 matches).
    
2. Fortified and traditional settlements: Pa / pā (319 matches) and kainga (6 matches).
    
3. Social groups and sacred or cultural sites: Māori (74 matches), iwi (10 matches), hapū (4 matches) and urupā (2 matches).

From there, certain data points were excluded based on their feature codes. These included HSTS (248 historical/prehistoric pā sites), ANS (3 ancient archaeological sites), PPLQ (2 abandoned settlements), CMTY (1 cemetery/urupā), PRK (1 historic reserve) and RSTN (1 former railway station). This was done to avoid including historical and unrelated locations that would not accurately represent the present day geographical distribution of Māori communities.

Afterwards, I asked Gemini to locate data points suggesting the presence of educational institutions, such as schools, universities and campuses. It identified 12 universities/campuses. During my preliminary research, I found that there are approximately 2,500 schools in the country. Surprisingly, the GeoNames dataset only consisted of 25 data points with the feature code SCH.

Additionally, I wanted to investigate whether there was any relationship between Maori communities and the popularity of rugby. I explored this by plotting the sporting infrastructure available in the country, including sports stadiums and major athletic parks. Although this approach is not necessarily the most efficient way of understanding the popularity of the sport, it provides a general idea of the geographical distribution of sporting infrastructure in relation to Maori communities. 

<div style="width:100%; height:70vh;">
  <iframe
    src="{{ '/assets/Maps/nz_present_maori_satellite.html' | relative_url }}"
    style="width:100%; height:100%; border:0;"
    loading="lazy">
  </iframe>
</div>
<p style="font-size: 0.75em; font-style: italic;">
Map of New Zealand's present Maori settlements, sporting infrastructure and uinversties. 
</p>

One interesting pattern I immediately noticed was that the vast majority of the identified Maori community locations were concentrated in the North Island. Out of the 203 data points, only seven were located in the South Island. However, higher education institutions such as universities were distributed relatively evenly across the two islands, whereas sporting infrastructure was again more concentrated in the northern part of the country.

<img src="{{ '/assets/images/Uni.jpeg' | relative_url }}"
     alt="Solar housing developments map"
     style="width: 100%; height:100%; display: block; margin: 0 auto;">
<p style="font-size: 0.75em; font-style: italic;">
  Figure 1. Map of Universities/Campuses 
</p>

These observations also allowed me to compare the map with my preliminary research. I came across a paper titled, _Looking Back and Looking Forward: Understanding and Addressing the Inequities for Māori in Aotearoa New Zealand's Education System_, which argues that educational inequalities experienced by Maori are not accidental or the result of Maori students having less academic ability. Instead, it discusses the lack of recognition given to the Maori language and culture within the local education curriculum.

Although my map does not directly support or disprove the arguments made in the paper, it provides an interesting geographical perspective. At first glance, the distribution of universities does not necessarily correspond with the concentration of Maori communities identified in the dataset. However, considering that approximately 76–77% of New Zealand's population lives in the North Island, it is difficult to draw a definitive conclusion about inequality in access to higher education.

With regard to sporting infrastructure, vast majoirty of the identified venues host international as well as provincial rugby union games, and all are located in the North Island. This reinforces my initial observations about the significant presence of rugby in Maori communities. However, the geographical distribution of stadiums alone cannot establish the popularity of rugby among Maori or prove differences in sporting preferences between Maori and other communities.

<img src="{{ '/assets/images/Sport.jpeg' | relative_url }}"
     alt="Solar housing developments map"
     style="width: 100%; height: 100%; display: block; margin: 0 auto;">
<p style="font-size: 0.75em; font-style: italic;">
  Figure 2. Map of major sporting stadiums and athleic fields
</p>

Around 99% of the technical work was done by the LLM. Apart from providing prompts and making a few adjustments to achieve the required output, Gemini read through approximately 67,000 data points, identified the relevant geographical information, filtered the required data and created the entirety of the map.

The LLM took no more than five to six minutes in total to complete the assigned tasks, excluding the time I spent providing prompts and reviewing the outputs. Unlike previous assignments, this process was considerably more efficient, as no extensive data cleaning or wrangling was required from our end, followed by running separate R code. Having the LLM perform the entire integrated process, from filtering the dataset to creating the map, made the exercise significantly more efficient.

This reminded me of an interesting point raised in From Web Cartographer to Prompt Cartography Director. Just as a novice cannot simply sit down and create a cartographic masterpiece using desktop GIS software, such as Josef Minard's famous map of Napoleon's March, having access to an LLM does not automatically make someone capable of producing an effective map. The tool itself does not guarantee the quality of the final product.

Another point raised in the book is that prompts should be treated as design specifications rather than informal conversational requests. Since we have not traditionally communicated with computers through natural language, most of us initially begin as relatively inexperienced prompters. We then become frustrated when outputs do not match our expectations, sometimes immediately attributing the shortcomings to the LLM itself.

In my case, I did not have to undertake extensive prompt engineering. Initially, the LLM had included prehistoric sites in the filtered dataset, which would not provide an accurate depiction of present day Maori communities. I therefore asked it to omit these data points. Secondly, to improve the visualisation, I asked it to make each category distinguishable through different colours rather than following one particular colour palette. This demonstrated that producing a satisfactory result is an iterative process rather than something that can necessarily be achieved through a single prompt.

Despite outsourcing most of the technical work, interpreting the data and making decisions based on the maps created are ultimately up to us. I did not initially assign the LLM to perform the diagnosis and interpretation of the maps. However, I believe AI could potentially provide a more comprehensive statistical interpretation, given its ability to process large amounts of information and perform calculations. For example, when I prompted Gemini to investigate the relationship between Maori communities and educational institutions, it calculated the median distance from a community to an educational site. This is something that could have taken me hours, if not days, to calculate manually without additional computational tools.

Another aspect of cartographic design I found interesting was Muehlenhaus's argument about anticipating the audience for a given map. I think it works both ways. Designing a map with a particular audience in mind helps ensure that its needs and expectations are addressed. However, I also think this can introduce biases. For example, when creating a map of a highly contested border for a particular group involved in the dispute, there is a possibility that the map could favour that group's territorial claims rather than accurately represent reality. Therefore, considering the intended audience is helpful, but I believe it should be done with caution.

One disadvantage of prompt cartography is that we can become overly reliant on the LLM and simply take its output at face value. We might not necessarily ask how it performed a given task or verify whether it accurately scanned all the data and completed the filtering process.

For example, if the data collection does not follow a regular format, the LLM might omit information if the particular search terms it is looking for are not present. Even in this assignment, the way it identified Maori communities was through a limited number of specific terms. It did not necessarily account for different dialects or alternative naming conventions used by particular communities or tribes. Unless the prompts are designed properly and the filtering process is checked, important information could easily be overlooked.

I would argue that human negligence in map making using LLMs could become more prevalent than when performing the entire process manually. When we manually clean and analyse data, we are more directly involved and likely to notice inconsistencies. With AI, there is a tendency to become detached from the technical process and trust the final output without properly examining how it was produced.

Despite these limitations, one of the biggest advantages I experienced was the freedom that prompting provided compared to the RMarkdown notebooks we used earlier in the course.
I was able to create the map much more freely according to my desired output. Compared to using R, where I had to consistently alter or update code for relatively minor changes to the visuals and other map features, here I could use natural language, almost as if I were asking another person to perform the task for me.

This was considerably more efficient. One issue I previously encountered when using R was finding the required code and consistently having to troubleshoot whenever I came across an error. With prompting, I could simply explain what I wanted changed and have the LLM make the necessary adjustments. However, having greater freedom in producing an output does not necessarily mean having a complete understanding of how it was generated.

Another limitation I encountered was the GeoNames dataset itself. It is not an accurate or comprehensive representation of all the variables I wanted to investigate. Despite there being approximately 2,500 schools in the country, only 25 were recognised in the dataset using the SCH feature code. Therefore, a comprehensive analysis of the relationship between Māori communities and access to education could not be conducted using GeoNames alone.

A dataset containing time-series information showing the movement and geographical distribution of Maori settlements over time would also have been interesting. This could provide insight into how the distribution of Maori communities has changed over the years, potentially allowing us to investigate the effects of colonisation and urbanisation. For this, relevant data could potentially be obtained from New Zealand's census department.

Ultimately, this demonstrates that geographical data is not simply an objective collection of information waiting to be visualised. The decisions made when selecting, categorising and filtering data directly influence the patterns that become visible. In this case, the map represents the Maori communities that could be identified through the selected GeoNames terminology, rather than necessarily representing their complete geographical distribution. While the LLM made the process significantly more efficient, the decisions behind what information was included and excluded remained important.

READY FOR GRADING
