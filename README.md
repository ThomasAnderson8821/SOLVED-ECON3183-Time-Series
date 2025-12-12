Download Link: https://assignmentchef.com/product/SOLVED-ECON3183-Time-Series

<p></p>
<p>
	<strong><span>ECON3183: Time Series Data Analysis</span></strong> 
</p>
<p>
	<strong><span>Individual Project</span></strong> 
</p>
<p>
	This document provides questions and requirements for the Individual Project of ECON3183, which accounts for 40% of the total marks.
</p>
<p>
	<em>A statement regarding academic honesty and the stance on using generative AI tools in this course:</em> 
</p>
<p>
	To achieve the desired learning outcomes for this course, students must complete individual assignments, a test, and a term project that involves conducting empirical investigations/studies related to economics or finance. Students are expected to obtain data from a reliable source, perform. exploratory data analysis, propose a causal inference strategy with justification, conduct empirical studies, and interpret the results independently.
</p>
<p>
	To ensure that students meet the intended learning outcomes for this course, generative AI tools are not allowed for any submissions (including drafts or final versions) unless otherwise specified in the assessment instructions. All work (including assignment reports, test answers, the term project report, and Stata codes) must be the student’s own or adequately attributed to its source. Using ChatGPT or other AI tools for CA is considered equivalent to receiving help from someone else. It raises concerns that the work is not the student’s own unless the instructor has provided specific instructions to the contrary.
</p>
<p>
	Penalties for unacceptable AI use may include resubmitting the work, partial mark deduction, or receiving zero marks for the corresponding CA component. Turnitin’s ‘Similarity Check’ and ‘AI detector’ features will be used to monitor the use of AI tools in this course.
</p>
<p>
	<strong>Deadline:</strong> by Dec. 21, 2025.
</p>
<p>
	<strong>Submission Method:</strong> 
</p>
<p>
	a) Submit your typing assignment report in a single PDF file to Turnitin ‘Submission Link: Individual Project - Report’ via iSpace. The file name of your PDF submissions should have the following format: ECON3183_Individual Project_Student ID_Name in Pinyin (e.g., ECON3183_Individual Project_190000001_Mi Lin) and
</p>
<p>
	b) Save your data and .do file(s) in a zip file. Name your zip file as ECON3183_Individual Project_Programme_Student ID_Name in Pinyin. Then, upload your file to ‘Submission Link: Individual Project - Stata Data and Program’ via iSpace.
</p>
<p>
	<strong>Assignment Guidelines:</strong> 
</p>
<p>
	Please note that this is not an essay-type assignment. Answer each of the following questions one by one. Modify the STATA example programs from the Lectures on iSpace as needed to address each question. Name your STATA programs (.do files) as “Q1”, “Q2_PartA”, “Q2_PartB”, etc., so that it is easy to match each program with its corresponding answer.
</p>
<p>
	<strong>Question 1 (20%): Interpret an Existing Study</strong> 
</p>
<p>
	<span>Referring to the paper by Chow and Wang&nbsp;(2010), “The Empirics of Inflation in China”, </span>on&nbsp;the&nbsp;first&nbsp;page,&nbsp;the&nbsp;last&nbsp;paragraph,&nbsp;the&nbsp;authors&nbsp;report&nbsp;that&nbsp;“Let ut&nbsp;&nbsp;=&nbsp;log(pt&nbsp;)&nbsp;— log(p*t) <span>be&nbsp;the&nbsp;estimated trend&nbsp;deviation&nbsp;of the log price level&nbsp;or the&nbsp;error&nbsp;correction term.&nbsp;We&nbsp;then&nbsp;regress&nbsp;dlog(pt&nbsp;)&nbsp;on&nbsp;dlog(M2t&nbsp;/yt&nbsp;),&nbsp;dlog(pt-1&nbsp;), and&nbsp;ut-1&nbsp;&nbsp;where&nbsp;dlog(xt)&nbsp;is defined&nbsp;&nbsp;as log(xt)&nbsp;— log(xt-1), &nbsp;…”.&nbsp;What&nbsp;is &nbsp;“trend”&nbsp;referred&nbsp;to&nbsp;in&nbsp;the&nbsp;first&nbsp;sentence,&nbsp;and&nbsp;for&nbsp;what&nbsp;purpose&nbsp;should&nbsp;it be&nbsp;estimated?&nbsp;Replicate the last two&nbsp;regression&nbsp;results&nbsp;reported&nbsp;at the&nbsp;end&nbsp;of this&nbsp;paper.&nbsp;Illustrate&nbsp;your&nbsp;understanding&nbsp;of this&nbsp;empirical&nbsp;approach.&nbsp;What&nbsp;is&nbsp;the&nbsp;specific purpose of&nbsp;these regressions? How should we interpret the estimated coefficients&nbsp;in&nbsp;this&nbsp;model?&nbsp;Illustrate&nbsp;your&nbsp;understanding&nbsp;that&nbsp;the&nbsp;coefficient&nbsp;on&nbsp;ut-1 &nbsp;is&nbsp;negative.</span> 
</p>
<p>
	<strong>Question 2 (80%): Mini Independent Empirical Study</strong> 
</p>
<p>
	Select an economy that interests you and download data for it from reliable source(s) for the following empirical investigations outlined in Part A and Part B. Each economy can be chosen by only one student. A data sign-up sheet is available on iSpace from 9 pm on November 28, 2025, where you can indicate your choice of economy by November 30, 2025. We will adhere to a ‘first-come, first-served’ principle.
</p>
<p>
	It is strongly advised that you verify data availability before finalizing your choice of economy using the data sign-up sheet, just as you would for your Final Year Project (FYP). To ensure fairness, once you register on the sign-up sheet, your chosen economy will be considered final and cannot be changed.
</p>
<p>
	Examples of reliable data sources include, but are not limited to:
</p>
<p>
	- IMF Data Portal: https://data.imf.org/ or https://data.imf.org/IFS,
</p>
<p>
	- World Bank Open Data: https://data.worldbank.org/,
</p>
<p>
	- Bank for International Settlements (BIS): https://data.bis.org/topics/EER,
</p>
<p>
	- Official Website of the Government Statistics Bureau (e.g., https://www.stats.gov.cn/),
</p>
<p>
	- Renowned University/Research Institution’s Website, e.g., UBC Sauder School of Business (maintained by Prof. Werner Antweiler) on exchange rates: https://fx.sauder.ubc.ca/, etc.
</p>
<p>
	which are all publicly available databases supplied by experts or organizations with a good reputation in the field, and that provide trustworthy, accurate, credible, and up-to-date information.
</p>
<p>
	Using data from non-authority sources could lead to failure in this assessment component.
</p>
<p>
	<strong>Part A (50%):</strong> 
</p>
<p>
	Download the following variables for an economy of your choice (Domestic) and the United States (Foreign) from reliable data source(s), starting from January 1970 (or as early as possible) to December 2024 (or as recent as possible).
</p>
<p>
	• Exchange Rate: Monthly average and daily of the Nominal Exchange Rate (St), defined as units of Domestic Currency per 1 unit of U.S. Dollar.
</p>
<p>
	• Domestic Prices: Monthly Consumer Price Index (CPI) for your chosen economy.
</p>
<p>
	• Foreign Prices: Monthly Consumer Price Index (CPI) for the United States.
</p>
<p>
	<strong>Use monthly data for Questions 1 to 3, and daily data for Questions 4 and 5. Provide comments on the results in the context of the economy you chose.</strong> 
</p>
<p>
	<strong>1. Data Preparation and Description (5%):</strong> <span>Introduce &nbsp;your&nbsp;&nbsp;data&nbsp;&nbsp;source.&nbsp;&nbsp;Convert seasonally&nbsp;unadjusted&nbsp;CPI&nbsp;data&nbsp;to&nbsp;seasonally&nbsp;adjusted&nbsp;data&nbsp;if&nbsp;the&nbsp;raw&nbsp;data&nbsp;is&nbsp;not already adjusted&nbsp;(Note:&nbsp;Exchange rates typically do not require&nbsp;seasonal&nbsp;adjustment,&nbsp;but verify this for your specific currency). Let pt &nbsp;be the Domestic CPI and p</span><ruby>t<rt>*</rt></ruby><span> bethe US&nbsp;CPI. &nbsp;Calculate&nbsp;the &nbsp;quarterly &nbsp;log-difference for both to derive inflation rates:&nbsp;πt&nbsp;&nbsp;= </span><span "="">Δln(p</span><span>t&nbsp;) and π</span><ruby>t<rt>*</rt></ruby><span> =&nbsp;Δln(p</span><ruby>t<rt>*</rt></ruby><span>).&nbsp;Plot the log-difference&nbsp;of the&nbsp;exchange&nbsp;rate, Δst =&nbsp;Δln(st&nbsp;),&nbsp;and&nbsp;&nbsp;the&nbsp;&nbsp;inflation&nbsp;&nbsp;differential, (&nbsp;πt &nbsp;— π</span><ruby>t<rt>*</rt></ruby><span> ). Comment&nbsp;on the summary&nbsp;&nbsp;statistics,&nbsp;stationarity, and the visual correlation between the two&nbsp;series.</span> 
</p>
<p>
	<strong>2. ADL Model Estimation (10%):</strong> <span>Relative &nbsp;&nbsp;Purchasing &nbsp;&nbsp;Power &nbsp;&nbsp;Parity &nbsp;&nbsp;suggests&nbsp;&nbsp;a&nbsp;relationship between changes in the exchange rate and inflation differentials. Let yt&nbsp;&nbsp;=&nbsp;Δst &nbsp;&nbsp;&nbsp;(depreciation &nbsp;&nbsp;rate) &nbsp;&nbsp;and &nbsp;&nbsp;xt&nbsp;&nbsp;=&nbsp;(πt &nbsp;— π</span><ruby>t<rt>*</rt></ruby><span>) &nbsp;&nbsp;(inflation &nbsp;&nbsp;differential). &nbsp;&nbsp;Estimate &nbsp;&nbsp;an&nbsp;ADL(p,&nbsp;r) model&nbsp;ofyt&nbsp;&nbsp;on&nbsp;xt:</span> 
</p>
<p>
	<span><br>
</span> 
</p>
<p>
	Choose values for p and r as you see fit and provide justifications. Interpret the coefficients. Does a rise in the inflation differential lead to a depreciation of the domestic currency in the short run? What about in the long run?
</p>
<p>
	3. Pseudo Out-of-Sample Forecasting (25%): Using the model you estimated in (2), perform. pseudo-out-of-sample forecasting for the period from January 2020 to December 2024 (or the most recent 5 years), employing a rolling-window approach with loops. Calculate the forecast errors. Plot these errors along with a confidence band (such as RMSE) to create a graph similar to the example discussed in the lecture notes. (Tip: In Stata, combining “graph twoway rarea” with line plots is useful here.) Comment on the forecasting performance. Does the PPP-based model predict exchange rate movements more accurately than a random walk?
</p>
<p>
	<strong>4. GARCH Modelling (5%):</strong> <span>Financial &nbsp;time &nbsp;series, &nbsp;particularly &nbsp;exchange &nbsp;rates,&nbsp;often&nbsp;exhibit &nbsp;volatility &nbsp;clustering.&nbsp;&nbsp;Using&nbsp;&nbsp;daily&nbsp;&nbsp;data&nbsp;&nbsp;on&nbsp;&nbsp;the&nbsp;&nbsp;exchange&nbsp;&nbsp;rate&nbsp;&nbsp;returns &nbsp;Δst&nbsp;,&nbsp;estimate&nbsp;an&nbsp;AR(p) model&nbsp;with&nbsp;GARCH(2,2) errors:</span> 
</p>
<p>
	<span></span> 
</p>
<p>
	<span>Choo</span><span>se &nbsp;a &nbsp;value &nbsp;for&nbsp;&nbsp;p &nbsp;as &nbsp;you&nbsp;&nbsp;see&nbsp;&nbsp;fit&nbsp;&nbsp;with&nbsp;&nbsp;justification.&nbsp;&nbsp;Interpret&nbsp;&nbsp;the&nbsp;&nbsp;ARCH&nbsp;&nbsp;term&nbsp;and&nbsp;GARCH&nbsp;term&nbsp;coefficients. What&nbsp;do&nbsp;they&nbsp;imply&nbsp;about the&nbsp;persistence&nbsp;of volatility&nbsp;shocks in this&nbsp;currency market?</span>
</p>
<p>
	<b>5. &nbsp;&nbsp;&nbsp;Volatility &nbsp;Analysis &nbsp;&nbsp;(5%): </b>Based&nbsp;&nbsp;on &nbsp;the &nbsp;&nbsp;regression&nbsp;&nbsp;results&nbsp;&nbsp;in &nbsp;&nbsp;(4),&nbsp;&nbsp;recover &nbsp;the conditional&nbsp;variance&nbsp;series σt(2)&nbsp;.&nbsp;Plot&nbsp;the&nbsp;depreciation&nbsp;rate&nbsp;from&nbsp;its&nbsp;mean&nbsp;along&nbsp;with <span>conditional&nbsp;standard&nbsp;deviation&nbsp;bands&nbsp;(±</span><span>t&nbsp;).&nbsp;Do&nbsp;you&nbsp;observe&nbsp;any&nbsp;sharp&nbsp;increases&nbsp;in&nbsp;volatility? &nbsp;Provide &nbsp;an &nbsp;economic &nbsp;interpretation&nbsp;&nbsp;of &nbsp;these &nbsp;volatility &nbsp;spikes&nbsp;&nbsp;for &nbsp;your&nbsp;specific economy.</span> 
</p>
<p>
	<b>Part B</b><b> </b><b>(30%):</b> 
</p>
<p>
	Download&nbsp;from&nbsp;reliable&nbsp;data&nbsp;source(s) the&nbsp;following&nbsp;monthly variables&nbsp;for the&nbsp;economy&nbsp;of&nbsp;your&nbsp;choice from&nbsp;1970m1 to&nbsp;2024m12&nbsp;(or available sample period):
</p>
<p>
	<span>• </span><b>Exchange Rate</b><b> </b><b>(</b><span>st </span><b>): </b><span>Monthly average nominal exchange rate&nbsp;(Domestic per USD).</span> 
</p>
<p>
	• <b>Domestic Price Level</b><b> </b><b>(</b>pt <b>):</b><b> </b>Monthly Domestic&nbsp;CPI.
</p>
<p>
	<span>• </span><b>Foreign Price Level</b><b> </b><b>(</b>pt(*)<b>):</b><b> </b>Monthly US&nbsp;CPI.
</p>
<p align="justify">
	<b>Theoretical</b><b> </b><b>Framework: </b>In&nbsp;international&nbsp;macroeconomics,&nbsp;the&nbsp;interactions&nbsp;between&nbsp;prices&nbsp;and&nbsp;exchange&nbsp;rates&nbsp;are&nbsp;central&nbsp;to&nbsp;the&nbsp;transmission&nbsp;of&nbsp;monetary&nbsp;shocks.&nbsp;We&nbsp;are&nbsp;analyzing a dynamic system involving three variables.&nbsp;Let:
</p>
<p>
	Nominal exchange rate appreciation/depreciation: &nbsp;&nbsp;&nbsp;et &nbsp;&nbsp;=&nbsp;Δln(st&nbsp;),
</p>
<p>
	Domestic&nbsp;Inflation: &nbsp;&nbsp;&nbsp;πt &nbsp;&nbsp;=&nbsp;Δln(pt&nbsp;),
</p>
<p>
	Foreign&nbsp;Inflation: <span>π</span>t(*)&nbsp;&nbsp;= <span>Δln(p</span>t(*)).
</p>
<p>
	We can construct a vector autoregression&nbsp;(VAR)&nbsp;system to&nbsp;analyze the&nbsp;dynamic&nbsp;feedback&nbsp;loops between these variables:
</p>
<p>
	zt&nbsp;&nbsp;= A0 &nbsp;+ A1zt-1 &nbsp;+ A2zt-2 &nbsp;+ … + Apzt-p &nbsp;+ ut
</p>
<p>
	where&nbsp;zt&nbsp;&nbsp;=&nbsp;[et, <span>π</span>t, <span>π</span>t(*)],.
</p>
<p>
	<b>1. &nbsp;&nbsp;&nbsp;VAR</b><b> </b><b>Estimation</b><b> </b><b>and</b><b> </b><b>Granger</b><b> </b><b>Causality</b><b> </b><b>(10%):</b><b> </b>Estimate&nbsp;a VAR(4) for&nbsp;the&nbsp;system&nbsp;zt&nbsp;&nbsp;=&nbsp;[et,&nbsp;πt,&nbsp;πt(*)],.&nbsp;Perform&nbsp;Granger&nbsp;Causality&nbsp;tests&nbsp;based&nbsp;on&nbsp;the&nbsp;estimated&nbsp;results&nbsp;of&nbsp;the&nbsp;VAR(4)&nbsp;model:
</p>
<p>
	o&nbsp;Does&nbsp;Domestic&nbsp;Inflation&nbsp;(πt&nbsp;)&nbsp;Granger-cause&nbsp;Exchange&nbsp;Rate changes&nbsp;(et&nbsp;)?
</p>
<p>
	o&nbsp;Does&nbsp;the&nbsp;Exchange&nbsp;Rate&nbsp;(et&nbsp;)&nbsp;Granger-cause&nbsp;Domestic&nbsp;Inflation&nbsp;(πt&nbsp;)&nbsp;(Exchange&nbsp;Rate &nbsp;&nbsp;Pass-Through)? &nbsp;&nbsp;Repeat &nbsp;&nbsp;the &nbsp;&nbsp;exercise &nbsp;&nbsp;to &nbsp;&nbsp;investigate &nbsp;&nbsp;the &nbsp;&nbsp;relationship&nbsp;between&nbsp;Foreign&nbsp;Inflation&nbsp;(πt(*)) and the&nbsp;Exchange&nbsp;Rate.
</p>
<p>
	Explain and comment&nbsp;on your&nbsp;results.
</p>
<p>
	<b>2. &nbsp;&nbsp;&nbsp;Lag Length Selectio</b><b>n</b><b> </b><b>(10%) </b>Should the VAR model&nbsp;estimated in&nbsp;(1)&nbsp;include&nbsp;more&nbsp;or&nbsp;fewer&nbsp;than&nbsp;four&nbsp;lags?&nbsp;Compute&nbsp;information&nbsp;criteria&nbsp;for&nbsp;lag&nbsp;lengths p&nbsp;=&nbsp;1 to p&nbsp;=&nbsp;12.&nbsp;Based on these statistics and considerations of&nbsp;autocorrelation in&nbsp;the residuals,&nbsp;justify&nbsp;your choice of&nbsp;the&nbsp;optimal&nbsp;lag&nbsp;length.
</p>
<p>
	<b>3. &nbsp;&nbsp;&nbsp;Impulse Response</b><b> </b><b>Analysis</b><b> (10%): </b>Now estimate the three-variable VAR(p) model&nbsp;using &nbsp;the &nbsp;lag &nbsp;length &nbsp;selected&nbsp;&nbsp;in&nbsp;&nbsp;(2).&nbsp;&nbsp;Conduct&nbsp;&nbsp;Impulse&nbsp;&nbsp;Response&nbsp;&nbsp;Functions&nbsp;&nbsp;(IRF)&nbsp;analysis based on this VAR&nbsp;model.
</p>
<p>
	o&nbsp;Plot the response of Domestic Inflation&nbsp;(πt&nbsp;) to a shock in the Exchange Rate&nbsp;(et&nbsp;).&nbsp;Is there evidence of “pass-through” inflation?
</p>
<p>
	o&nbsp;Plot the response of&nbsp;the Exchange Rate&nbsp;(et&nbsp;) to a shock in Domestic Inflation&nbsp;(πt&nbsp;).&nbsp;Provide&nbsp;&nbsp;comments&nbsp;&nbsp;on&nbsp;&nbsp;the&nbsp;&nbsp;magnitude,&nbsp;&nbsp;direction,&nbsp;&nbsp;and&nbsp;&nbsp;persistence&nbsp;&nbsp;of &nbsp;these&nbsp;responses in the context of&nbsp;the&nbsp;economy you&nbsp;chose.
</p>
<p>
	o&nbsp;Plot the&nbsp;response&nbsp;of the&nbsp;Exchange&nbsp;Rate&nbsp;(et&nbsp;) to a&nbsp;shock in&nbsp;Foreign&nbsp;Inflation&nbsp;(πt(*)).&nbsp;Provide&nbsp;&nbsp;comments&nbsp;&nbsp;on&nbsp;&nbsp;the&nbsp;&nbsp;magnitude,&nbsp;&nbsp;direction,&nbsp;&nbsp;and&nbsp;&nbsp;persistence&nbsp;&nbsp;of &nbsp;these&nbsp;responses in the context of&nbsp;the&nbsp;economy you&nbsp;chose.
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com