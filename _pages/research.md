---
layout: page
permalink: /research/
title: research
nav: true
nav_order: 1
---

My research centers on the measurement and mismeasurement and how these elements can result in misestimation of food security, welfare, and agricultural outcomes. I focus on how data, methods, and assumptions shape (and sometimes distort) our understanding of well-being. Across settings around the world, my work examines the links between people and their risky environments, exploring how they pursue survival, recovery, and resilience in the face of uncertainty and risk.

I also study the process of economic research, including ethics and generative AI in research and gender in the profession. My book with Jeffrey Michler, [*Research Ethics in Applied Economics: A Practical Guide*](https://www.routledge.com/Research-Ethics-in-Applied-Economics-A-Practical-Guide/Josephson-Michler/p/book/9780367457419), is available from [Routledge](https://www.routledge.com/Research-Ethics-in-Applied-Economics-A-Practical-Guide/Josephson-Michler/p/book/9780367457419) and [Amazon](https://www.amazon.com/Research-Ethics-Applied-Economics-Practical-ebook/dp/B0BX9F56CF).

For a full list of publications, see my [CV]({{ '/cv/' | relative_url }}) or [Google Scholar profile](https://scholar.google.com/citations?user=pnF-j68AAAAJ).

## Measurement in Weather and Agriculture

### Estimating the Impact of Weather on Agriculture

This work seeks to quantify the significance and magnitude of the effect of measurement error in satellite weather data on modeling agricultural production, agricultural productivity, and resilience outcomes. We combine geo-spatial weather data from a variety of satellite sources with the geo-referenced household survey data from seven sub-Saharan African countries that are part of the World Bank Living Standards Measurement Study – Integrated Surveys on Agriculture initiative. Our goal is to provide systematic evidence on which weather metrics have strong predictive power over a large set of crops and countries and which metrics are only useful in highly specific settings. More details available on [OSF](https://osf.io/8hnz5/) with a [working paper on arXiv](https://arxiv.org/abs/2012.11768) and from the [World Bank](https://openknowledge.worldbank.org/handle/10986/36643). Collaborators: T. Kilic (World Bank), J.D. Michler (UArizona), S. Murray (World Bank).

Our two publications from this project have been published in the *Journal of Development Economics*: [“Privacy protection, measurement error, and the integration of remote sensing and socioeconomic survey data”](https://www.sciencedirect.com/science/article/pii/S0304387822000839) and [“The Mismeasure of Weather: Using Earth Observation Data for Estimation of Socioeconomic Outcomes.”](https://www.sciencedirect.com/science/article/abs/pii/S030438782500104X) We also have a working paper available on arXiv: [“The Mis-Measure of Weather: Using Remotely Sensed Earth Observation Data in Economic Contexts.”](https://arxiv.org/abs/2409.07506)

A related strand of this work interrogates the robustness of weather-based identification strategies themselves. “Cloudy With A Chance of Significance: Specification Search and the Illusion of Exogeneity in Remotely Sensed Weather Data” (with J.D. Michler, C. Agme, T. Kilic) examines how sensitive commonly used weather instruments are to specification choices, serving as a direct stress test of the methods underlying much of the applied weather-economics literature, including our own.

### Leveraging in Situ Sensors to Improve Measurement of Weather, Climate Variability, and Links to Socioeconomic Outcomes

This work investigates how improvements in local weather measurement can enhance our understanding of the links between climate variability and agricultural outcomes in Sub-Saharan Africa. Accurate rainfall data are essential for modeling agricultural production, yet existing weather information remains limited due to the sparse coverage of high-quality ground stations. We combine rainfall measurements from professional weather stations, community-level in situ sensors, and widely used remote sensing earth observation (RSEO) products to evaluate how differences in data quality and granularity affect estimates of maize yields in Uganda. We have a working paper, available upon request. Collaborators: A. Paolantonio (World Bank), E. Clemente (World Bank).

### Uses and Misuses of Weather, Land Use, and Land Cover Data in Geospatial Impact Evaluations

This work explores the opportunities and challenges of incorporating gridded weather and earth observation (EO) data into impact evaluations. These data sources offer powerful tools for capturing environmental context, external shocks, and even outcomes that may be missed by traditional surveys due to spatial or temporal limitations. We identify several of the most common pitfalls researchers face when using gridded weather, vegetation, land cover, and extreme event data in applied research. The objective of this work is to provide practical guidance and resources to help researchers thoughtfully select, process, and integrate these datasets, ensuring robust and transparent impact evaluation design in geospatial contexts. We have a working paper, available upon request. Collaborators: E. Benami (Virginia Tech), M. Cecil (University of Maryland), J.D. Michler (UArizona), G. Maskell (Potsdam Institute for Climate Impact Research).

### Crop Productivity Dynamics Across Sub-Saharan Africa

This project studies how smallholder crop productivity changed between 2008 and 2021 in six Sub-Saharan African countries: Ethiopia, Malawi, Mali, Niger, Nigeria, and Tanzania. Using harmonized World Bank LSMS-ISA data, we measure productivity as real output value per hectare and estimate a common set of trend specifications at four levels of aggregation: the plot, household, plot manager, and geographic cluster. We find little evidence of broad-based productivity growth, but the conclusion depends on the level of aggregation. Plot-level specifications often suggest decline, while more aggregated specifications are generally flat. A within-between decomposition for a balanced household panel shows that the overall decline is driven primarily by a negative between-household component rather than within-household deterioration, and a parallel decomposition of labor shows a shift from family to hired labor without corresponding productivity gains. These findings suggest that widely used aggregation choices can materially change inference about agricultural productivity trends, and they help explain why evidence of broad-based gains remains limited. We have a working paper, available upon request. Collaborator: R. Guerra Su (TAMU).

### wxsum and wxsumR: Tools for Weather Data Processing

Alongside this research, we've developed a pair of packages for processing temperature and precipitation data for economic analysis: *wxsum* for Stata (available via SSC: `ssc install wxsum`, and on [GitHub](https://github.com/jdavidm/wxsum)) and *wxsumR* for R (forthcoming). A companion methods paper (with J.D. Michler, O. Barriga Cabanillas, A. Michuda, J.C. Oliver), forthcoming in the [*Stata Journal*](https://www.stata-journal.com/), documents the approach behind these tools.

## Households and Food Security

### Agricultural Commercialization and Gender

This work explores agricultural commercialization, which is frequently promoted as a pathway to rural development in Sub-Saharan Africa, and asks how gender shapes who takes part in agricultural markets and who benefits. Using Living Standards Measurement Study – Integrated Surveys on Agriculture data for Ethiopia, Nigeria, and Tanzania, we find that gender disparities in commercialization are context-specific, underscoring the need for country-tailored interventions that address institutional and market barriers faced by women farmers. This is the focus of [“Gender and Agricultural Commercialization in Sub-Saharan Africa: Evidence from Three Panel Surveys,”](https://arxiv.org/abs/2509.19556) which is available as a working paper on arXiv. A second paper, “Land, Not Markets? Decomposing Gender Gaps in Smallholder Commercialization in Sub-Saharan Africa,” asks whether gaps in endowments or in market access explain these differences. We find that within-crop selling explains most of the gap, and that land endowments, rather than market access, account for most of what can be explained. Both papers are currently in review. Collaborators: K. Kafle (TAMU), W. Li (TAMU).

### Market Completeness in Labor Markets

This work delves into the neoclassical agricultural household model and its assumptions that production and consumption decisions are independent when markets are complete. In low-income settings where many households are both producers and consumers of agricultural goods, this assumption may not hold. This project tests whether production decisions are separable from household characteristics among rice-farming households in the Central Luzon provinces of the Philippines. Using four decades of household data, we examine how household demographics relate to labor demand and how these relationships have evolved alongside major economic and institutional changes. This work demonstrates the importance of context in assessing market completeness and the continued relevance of testing separability assumptions when modeling farm household decision making. We have a working paper, available upon request. Collaborators: E. Kee Tui (Cornell), J. Michler (UArizona).

### Intra-Household Allocation and Resources

This work examines how resources, income, and decision-making authority are distributed within households, and what that distribution means for welfare outcomes. [“Intra-Household Management of Resources: Evidence from Malawi”](https://link.springer.com/article/10.1007/s11150-024-09698-6) and [“Intra-Household Inequality in Food Expenditures and Diet Quality in the Philippines”](https://link.springer.com/article/10.1007/s12571-024-01485-6) (with Z. Wang, F. Dizon) look at how household structure shapes consumption and nutrition outcomes. “Women and Wallets: Financial and Social Change in Rural Bangladesh” (with M.C. Salamanca Patiño) extends this line of inquiry to financial decision-making and social change in a new setting.

### Measuring Food Security in Disasters

Current food insecurity measures have been used in disaster contexts, but there are distinct challenges to food security in a post-disaster context. Providing sufficient calories while also addressing dietary quality and nutrition is difficult to do in a disaster setting, with widespread disruption to infrastructure, supply chains, and organizational and social systems. Thus, this research works to establish a new metric that captures dimensions of food insecurity affected in a disaster context, in order to improve food security measurement, better estimate food insecurity prevalence during community-level disruptions, and enhance emergency food assistance to support families coping with widespread disruption to infrastructure, supply chains, organizational and social networks, personal property, and daily routines. Collaborators: N. Koyratty (IFPRI), L. Clay (University of Maryland), M. Niles (Brown).

A publication from this project was published in the *Journal of the Academy of Nutrition and Dietetics*: [“A Mixed-Methods Approach to the Development of a Disaster Food Security Framework.”](https://www.sciencedirect.com/science/article/pii/S2212267223002368) A related paper, currently in review with N. Koyratty, C. Byker-Shanks, M. Niles, S. Bliss, and L. Clay, presents the development and psychometric validation of a Disaster Food Security Scale, a concrete step toward the new metric described above.

## Climate, Crises, and Resilience

### Valuation of Climate and Human Behavior

This project explores how people and institutions value the economic and social dimensions of climate change and adaptation. We use an experiment to study how information about climate impacts affects charitable donations to climate activism, and we review the methods used to estimate the costs and benefits of adaptation. Together, this work shows that valuation is shaped both by the limits of data and methods and by how people interpret and engage with climate risks. The experimental study, [“The Cost of Climate Action,”](https://doi.org/10.1017/age.2026.10033) is published in the *Agricultural and Resource Economics Review* (2026). The review, [“The Economics of Climate Adaptation,”](https://arxiv.org/abs/2411.16893) is forthcoming in *Environment and Development Economics*. Collaborators: S. Wetherell (Oxford), R. Guerra Su (TAMU), G. Collins (TANGO), K. Jacobs (UArizona).

### Coping with Extreme Heat

This project examines how households in Puerto Rico cope with extreme heat, extending the climate-hazard agenda beyond drought and rainfall variability to heat as a distinct risk. Using a survey of 500 households, we study cooling strategies, particularly the use of air conditioning, and how asset constraints and perceptions of heat risk shape them. We ask whether distorted beliefs about heat lead households to under-invest in adaptation, and whether past shocks, such as Hurricane Maria, have changed how they perceive and respond to heat. Collaborator: J. Lanser.

### The Value of Public Lands

Federal public lands make up nearly 40 percent of Arizona's land area, but assessments of the recreation they support usually report visitor spending, jobs, and output rather than the benefits visitors themselves receive. This project reports both, combining input-output modeling of economic contributions with benefit transfer estimates of recreation use value for lands managed by the U.S. Forest Service, National Park Service, and Bureau of Land Management. We find that the two measures rank recreation settings differently: spending-based reporting understates the importance of near-metropolitan, day-use sites, with implications for how managers prioritize recreation investment. Collaborator: J. Taylor.

## Ethics, Generative AI, and Machine Learning

### Public Use, Private Lives: Informed Consent for Public Use Survey Data

This work revisits informed consent for household survey data that are released for public use. Respondents agree to take part in a specific survey, but their data may later be shared, linked, and reused by researchers they will never meet, for purposes no one anticipated at the time of collection. We examine what meaningful consent looks like under these conditions and what it implies for the institutions that collect and release survey data and for the researchers who use it. The project builds on earlier work on ethics in development research, including [“What Do You Mean by ‘Informed Consent’? Ethics in Development Research”](https://onlinelibrary.wiley.com/doi/full/10.1002/aepp.13112) (with M. Smale) in *Applied Economic Perspectives and Policy*. Collaborators: A. Palacios-López (World Bank), T. Kilic (World Bank).

### Mining Meaning: Generative AI and Literature Reviews

This work evaluates whether large language models (LLMs) can support rigorous, high-stakes literature review tasks in economics. We focus on research that uses weather shocks, such as rainfall variation or temperature extremes, as instrumental variables to identify causal effects. Weather IVs are widely used but actively debated, making them a useful stress test for whether LLMs can synthesize complex and contested literatures. We assess LLMs' ability to compile and summarize requested information from a large body of work. Collaborators: J.D. Michler (UArizona), K. Douglas (UC Davis).

### AI and the Future of Economic Research

This work reviews how artificial intelligence is reshaping applied economics research and outlines directions for the agricultural and applied economics community. We treat AI as a tool, not a coauthor, and emphasize a central through line: meaningful human oversight is essential. We synthesize what AI can and cannot do well as research support alongside the key conceptual and ethical risks. We also discuss AI use in peer review, arguing that potential conveniences are outweighed by practical and ethical concerns. We then review evolving publisher, journal, and institutional guidelines for authors and reviewers, highlighting the importance of disclosure and clear standards, and offer recommendations for best practices that balance time savings with skill development, identify points of consensus and disagreement, and anticipate how norms and incentives may need to adapt as the technology continues to change. This work has been retitled “Riding the Wave or Drowning in the Sea? A Review of Generative Artificial Intelligence in Applied Economics Research and Directions for the Future” (with J. Ricker-Gilbert, Purdue) and is currently in review.

### TRACE: A Lifecycle Framework for AI Disclosure in Science

This paper proposes a lifecycle framework for disclosing AI use in scientific research, moving from general principles about AI's role in economics (above) toward a concrete, actionable disclosure standard. Currently in review.
