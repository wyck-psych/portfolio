
Westwood (2025) demonstrated that a custom-built AI agent can maintain a coherent persona across items, produce internally consistent response patterns, and evade detection on many widely used measures. Westwood's article has generated much commentary (Phillips, 2026; Westwood & Frederick, 2026; Van der Stigchel et al., 2026).

While Westwood (2025) convincingly demonstrates the *capability* of AI agents to avoid detection, it does not demonstrate that AI agents are currently being deployed at a meaningful prevalence to threaten online survey research. The threat of AI agents does not depend on agent capabilities alone, but also depends on having *access* to surveys, *incentives* for completing surveys, and the ability to *scale* to a large number of completions. 

Prior research suggests that different online survey platforms have substantial differences in quality, which may be a more pressing issue for researchers than the threat of AI agents. The authors distinguished between platform types: direct first-party panels (Prolific, CR Connect, Verasight, MTurk), hybrid panels (Prodege, Dynata), and marketplace platforms (Qualtrics panels, Prime panels, PureSpectrum, Cint). 

It is important to distinguish automated AI agents from AI-assisted human responding, where participants use AI tools to help answer items, typically on open-ended items. Many behavioral indicators are consistent with both AI-assisted and AI-agent responding. 

All respondents completed the same Qualtrics survey which included behavioral quality assessments, AI agent detection probes, classic judgment and decision-making paradigms, and metadata collection. 

The primary detection method was the automated environment flag from Prolific's proprietary authenticity checker. This system performs 3 types of verification: (1) monitoring for signatures of automation and virtual hardware, (2) monitoring navigation, input, and timing patterns, (3) monitoring network and session metadata. The authors claim that this method achieved perfect performance in pre-testing (AUC = 1.0, 100% sensitivity, 100% specificity). 

The secondary detection method included a battery of 6 indicators selected based on their performance in pre-testing. These include: (1) total mouse movement count, (2) reCAPTCHA v3 score, (3) Research Defender risk classification, and (4-6) three "cognitive trap" items based on well-known visual illusions. The authors claim that in pre-testing, 92% sensitivity and 99.2 specificity was achieved with a threshold of 4 or more flags. 

Seven behavioral measures were included: attention, comprehension, honesty, engagement, within-subjects consistency, between-subjects consistency, and open-ended response quality. Additionally, several metadata measures were recorded: LLM use in open-ended responses, naivety, ecosystem activity, duration, device type, cheating (tab switch + correct response), fraud risk, and cost per quality response. 

A key result is that almost all of the flagged respondents were from MTurk. All other platforms had overall primary detection rates below 2%, with most below 1%. Platform types did not significantly differ on primary detection rates. 

The primary detection method may be mostly flagging traditional bots rather than AI agents, since the data profile matches that of traditional bots. Specifically, flagged respondents had poor open-ended response quality, which is inconsistent with LLMs. The authors tested 3 custom agents and compared the flagged custom agents to the primary flagged group. The two groups differed significantly, which suggests that the primary detection method mostly flagged traditional bots. 

**The main result of the study is the most online sample providers (excluding MTurk which is now shut down) exhibit little to no evidence of AI agent responding.** 