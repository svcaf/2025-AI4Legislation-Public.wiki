Welcome to the 2025-AI4Legislation-Public wiki!

[[Project Submission:Example Email]] An example email about how to submit your project

## Project Ideas

[[California Law Audit]]

[[AI for Automated Ballot Filling]]

| **Project Idea**               | **Description**                                                                 | **Potential Impact**                                                                 |
|-------------------------------|----------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| Law Evaluation System         | AI ranks laws based on effectiveness, public support, and constitutional alignment. | Identifies outdated or ineffective laws for revision.                                |
| Voter Digital Twins           | AI models simulate voter preferences to predict policy outcomes.                | Enhances understanding of public sentiment; privacy concerns must be addressed.      |
| Martian Constitution          | AI designs a constitution for a Martian colony using first-principles thinking. | Explores innovative governance models for new societies.                             |
| AI Ballot Assistant           | AI helps voters complete ballots based on their preferences.                    | Increases voter participation with safeguards for transparency.                      |
| Legislative Drafting Aid      | AI assists legislators in drafting bills, ensuring consistency and identifying issues. | Speeds up law creation while maintaining quality (Harvard AI in Legislation).        |
| Impact Prediction Tool        | AI forecasts societal, economic, and environmental impacts of proposed laws.    | Enables proactive policy adjustments (Deloitte AI for Legislation).                 |
| Legal Language Simplifier     | AI translates complex legal texts into plain language.                          | Improves public understanding and trust in laws.                                     |
| Demographic Impact Analyzer   | AI assesses laws’ effects on different demographics.                            | Promotes equitable legislation by identifying disparities.                           |
| Public Consultation Enhancer  | AI analyzes and summarizes public comments on legislation.                      | Amplifies diverse voices in the legislative process.                                 |
| Digital Democracy Platform    | AI-moderated platform for citizens to propose and debate laws.                  | Strengthens direct democracy; needs robust moderation to prevent misinformation.     |
| Regulatory Compliance Assistant | AI helps businesses comply with regulations.                                   | Reduces compliance costs and regulatory burdens.                                     |
| Fair Fine Calculator          | AI determines fines based on infraction severity and offender finances.         | Promotes fairness in enforcement; requires ethical calibration.                      |
| AI Small Claims Court         | AI adjudicates small claims cases for quick rulings.                            | Increases judicial efficiency with oversight for fairness.                           |
| Sentencing Predictor          | AI suggests sentencing guidelines based on recidivism data.                     | Balances rehabilitation and safety; must avoid bias (UNU AI and Law).                |
| Policy Simulation Engine      | AI simulates policy outcomes in virtual environments.                           | Allows testing of policies before implementation (Deloitte AI for Legislation).      |
| Legislative Trend Forecaster  | AI identifies trends requiring new legislation.                                | Keeps lawmakers proactive in addressing emerging issues.                             |
| Bias Detector in Laws         | AI scans laws for biases and suggests amendments.                               | Promotes equitable laws; addresses systemic issues (UNU AI and Law).                 |
| Ethical AI for Law Enforcement| AI systems prioritize human rights and privacy in enforcement.                  | Enhances trust in law enforcement with strict ethical guidelines.                    |
| Treaty Negotiation Assistant  | AI aids international treaty negotiations with data analysis.                   | Facilitates global cooperation and efficient negotiations.                           |
| Global Legal Harmonizer       | AI aligns laws across jurisdictions for international cooperation.              | Simplifies global trade and legal interactions.                                      |

These ideas draw inspiration from recent advancements, such as AI’s use in assessing legislative impacts (e.g., predicting health outcomes with 95% accuracy) and simulating policy interventions (Deloitte AI for Legislation).

## Programming Resources

[[Legislative Data API Resource Report 2025]]

### BillTrack50 API
Karen Suhaka (founder of BillTrack50) has generally offered all competitors access to the BillTrack50 APIs for the duration of AI4Legislation (expires August 1, 2025). BillTrack50 offers bill and legislative tracking, including identifying similar legislative documents in different states. More information on BillTrack50 can be found on [the BillTrack50 website](https://www.billtrack50.com/info/).

**Please contact Karen@LegiNation.com for details on how to access the API, and make sure to CC cynthia@svcaf.org in your email.**

### Karen Suhaka - Founder of BillTrack50
Karen has also offered her mentorship to competitors, and encourages you to reach out to her for advice, programming help, and project tips! Please email her directly at Karen@LegiNation.com. General advice may be shared with other competitors, and anything strictly relating to a single project will be kept confidential.

### LegiScan Public API
LegiScan offers two free versions of their legislative data services, from bill monitoring to legal text JSONs. Learn more about registering and generating an API key on [the LegiScan website](https://legiscan.com/).


### Digital Democracy
 
Digital Democracy, a CalMatters project, is an AI-powered platform enhancing transparency in California’s state government. Launched in 2024, it provides free access to a comprehensive, searchable database of legislative information, including every word spoken in public hearings, campaign donations, bills introduced, and votes cast. Designed for citizens and journalists, it tracks the activities of California’s 120 legislators, offering detailed profiles, voting histories, and financial data. Built with Cal Poly and 10up, and funded by the Knight Foundation and Arnold Ventures, Digital Democracy fosters civic engagement and accountability, empowering users to understand and influence state policy.[link](https://calmatters.digitaldemocracy.org/about-digital-democracy)

### data.gov

Data.gov is the U.S. government's open data platform, providing free access to a vast collection of federal, state, and local government datasets. Launched in 2009, it promotes transparency, innovation, and public engagement by making government data available in machine-readable formats. The platform hosts over 300,000 datasets covering topics like agriculture, health, education, and climate. Users, including researchers, developers, and citizens, can explore, download, and utilize data to create applications, conduct analyses, or inform decision-making. Data.gov also offers tools, APIs, and resources to encourage collaboration and foster data-driven solutions for societal challenges.


Okay, here is a markdown table summarizing the API resources, designed to help developers quickly find relevant ones:

| Resource Name | Primary Data Focus | Coverage | Data Formats | Access Method | Cost Indication | Key Developer Info/Notes |
|---|---|---|---|---|---|---|
| **BillTrack50 API** | Legislation | Fed & State | JSON [1] | API Key [1] | Freemium, Paid [2] | REST API; AI-generated summaries, similar bill search; Rate limits: 5 req/sec, 5k req/day.[1] No specific non-profit discount, students may inquire.[3] |
| **LegiScan API** | Legislation | Fed & State [4] | JSON, CSV (for datasets) [5, 6] | API Key [7] | Freemium (OneVote), Paid (OneVote+, GAITS Pro) [4] | Pull API for JSON data; Bulk state datasets available [5, 6]; Refer to API User Manual for full details.[8] |
| **Plural Policy API** | Legislation | Fed & State (incl. PR, DC) [9, 10] | JSON (likely REST [11]) | API Key [12] | Freemium, Paid [9, 13] | Real-time alerts, AI-powered insights (summaries, trends, global bill search) [14, 12]; Bulk downloads available.[12] Inquire for non-profit discount.[9] |
| **Congress.gov API** | Legislation | Federal [15] | XML, JSON [15] | API Key (via Data.gov) [15] | Free [15] | Authoritative federal data (API v3) [15]; Bill Status bulk data also available [16]; GitHub repo for docs.[15, 16] |
| **Digital Democracy API** | Legislation (CA focus) | State (California) [17, 18] | JSON [17] | Registered Users [17] | Free (non-commercial use) [17] | AI-powered platform; Provides hearing transcripts, campaign donations, votes [17, 18]; API v0.5.[17] |
| **Open States API (Plural Open)** | Legislation | State (incl. PR, DC) [19] | JSON (REST API v3 [20]), GraphQL (for openstates.org) [21] | API Key (via open.pluralpolicy.com) [10, 20] | Paid (Inquire via Plural Policy) [9] | Standardized multi-state data model (Jurisdiction, Bill, Vote, Person, etc.) [19]; API v3 uses `x-api-key` header.[20] |
| **Free Law Project API (CourtListener)** | Judicial/Legal Data | Fed & State [22] | JSON, Bulk Data [22] | API Key/Open [22, 23] | Free [22] | Opinions, dockets, judge data, oral arguments [22, 24]; New Citation Lookup API (POST) [23]; Juriscraper Python library for scraping.[22, 25] |
| **LobbyingData.com API** | Lobbying | Federal [26, 27] | JSON, CSV, DTA, PKL [27, 28] | API Key / AWS S3 [28, 29] | Paid (Custom Quotes, $150-$750/purchase range) [27, 28, 30] | REST API [29]; 24+ years historical data; Tracks contracts, entities, lobbyists, bills/issues lobbied [26, 27]; Academic discount via Dewey.[29] |
| **Senate Lobbying Disclosure Act (LDA) API** | Lobbying | Federal [31, 32] | JSON [31] | API Key (Registered) or Anonymous [31] | Free [31] | REST API v1; Access to LD-1, LD-2, LD-203 filings [31, 32]; Rate limits vary by auth (Anon: 15/min; Key: 120/min or 20k/hr).[31] |
| **CAL-ACCESS (California)** | Lobbying & Campaign Finance | State (California) [33] | Tab-delimited text files (bulk) [33] | Downloadable files [33] | Free [33] | Raw data updated daily; Not a direct API, but bulk data for database creation.[33] |
| **San Francisco Ethics Commission API** | Lobbying | Local (San Francisco) [34] | SODA API (JSON implied) [34] | API (SODA) [34] | Free [34] | Data on lobbyist contacts, actions influenced, payments.[34] |
| **New York Lobbying Data (Open NY / COELIG)** | Lobbying | State (New York) [35, 36] | CSV, JSON, RDF, XML [22, 35] | Datasets on Open NY portal [35, 36] | Free [35, 36] | Lobbyist registrations, bi-monthly reports, client semi-annuals.[22, 35, 36] |
| **OpenFEC API** | Campaign Finance | Federal [37, 38] | JSON, CSV (implied) [37] | API Key (api.data.gov), DEMO_KEY [37] | Free [37] | RESTful; Data updated nightly; Swagger schema at `/swagger` [37]; Rate limits: 1k/hr default (can request 7.2k/hr).[37, 38] |
| **OpenSecrets (Custom Data)** | Campaign Finance & Lobbying | Fed & State [39] | Custom (Files) [39] | Direct Request (commercial@opensecrets.org) [40, 39] | Paid (Custom Quotes) [40, 39] | Public API discontinued Apr 2025 [40]; 30+ years historical data via custom request.[39] |
| **Data.gov** | Various Gov Data | Federal, State, Local [41] | Varies | Varies (CKAN API for catalog [42]) | Mostly Free | Portal to discover government datasets (incl. Congress.gov, Open NY).[15, 41, 42] Not a specific legislative API itself. |


## Other Resources

### Join our Competition Discord!
All updates will be announced in our Discord server: https://discord.gg/wXwFDWTdqc . This link will never expire, so feel free to share it with your teammates or friends who may be interested in participating.

### FAQ
The FAQ is available at the repo's [Discussions section](https://github.com/svcaf/2025-AI4Legislation-Public/discussions). Please ask additional questions in a new comment on the FAQ Discussion thread or in the #questions channel in the Discord server.

### Seminar Series - [RSVP here!](https://docs.google.com/forms/d/e/1FAIpQLSdnUjrQ6Rf-SnRhBJvzbp9_hXPW0Ck26uZAa2w4NL9f5cvSrA/viewform?usp=header)
We will host informational seminars each month via Zoom, featuring entrepreneurs from various Civic Tech projects to speak about their experience with current AI-powered legislative solutions. During this seminar, you will have the opportunity to ask questions to industry veterans directly and gain insight on ways to approach or improve your competition submission.

1. [Featuring Legalese Decoder](https://www.svcaf.org/2025/03/seminar-series-ai4legislation-featuring-legalese-decoder/): **Wednesday April 2, 2025 at 6:30PM to 7:30PM** (Pacific)
   - [YouTube Recording](https://www.youtube.com/watch?v=KZrk8SJIcX8)
   - [Webinar Recap](https://www.svcaf.org/2025/04/ai4legislation-seminar-perspectives-and-qa/)
2. Featuring [BillTrack50/LegiNation](https://www.svcaf.org/2025/04/seminar-series-ai4legislation-featuring-billtrack50/): **Monday April 28, 2025 at 12:00PM to 1:00PM** (Pacific)
   - [YouTube Recording](https://www.youtube.com/watch?v=X5vW32HjQpY)
   - [Webinar Recap](https://www.svcaf.org/2025/04/webinar-recap-billtrack50-with-karen-suhaka/)
3. Featuring Liang Guo, AI data analysis expert: **Sunday June 8, 2025 at 11:00AM to 12:00PM** (Pacific)

### Sample Project Submission
An example project submission email can be found at the corresponding [Github Wiki page](https://github.com/svcaf/2025-AI4Legislation-Public/wiki/Project-Submission:Example-Email).

### Want to Support AI4Legislation or SVCAF?
* Volunteers: The AI4Legislation Project Team is currently fielding applications for volunteers. For more information, refer to our [Call for Volunteers page](https://www.svcaf.org/2025/02/call-for-volunteers-for-ai4legislation-using-ai-to-enhance-civic-awareness-and-action/). If you interested, please reach out to info@svcaf.org.
* Donations: SVCAF accepts donations year-round [here](https://www.svcaf.org/donations/). To donate directly to the competition, please clearly memo on your check or online transfer method that the funds shall be allocated toward AI4Legislation. Donations will be contribute primarily to the total prize pool and project's logistics.
