#Detection_Data

Data for detection can be broadly categorized into response data, response paradata, and response metadata. 

**Response data** describe the content of the responses themselves, such as the selected option in a multiple-choice item or the string of characters in an open-ended item, and derived metrics like total scores or subscores. Most psychometric methods focus on response data as the only source of information. For example, the Rasch model (a.k.a. the 1PL IRT model) uses only the total score to estimate respondent abilities. For the purpose of AI response detection, response data remain a critical source of information, especially for open-ended items. 

**Response paradata** describe the response process (e.g. response times, mouse movements, or keystrokes). Response paradata are typically collected in process/log files, while contain long sequences of time-stamped events. Events include various types of user interactions and system changes, such as clicking on answer choices, switching tabs, or using copy/paste. For the purpose of AI response detection, response paradata is a critical source of information as various forms of genuine and AI-assisted responding may differ on paradata features. 

**Response metadata** include additional contextual information about the response beyond the content of the response or the response process, such as network, software, hardware, or geolocation information. Response metadata can be helpful for identifying potential fraud, such as when multiple responses share the same IP address. Additionally, metadata features like device type are important to control for before analyzing many paradata features. For instance, participants using a mobile phone with a touchscreen likely systematically differ in many process features compared to those using a computer with a keyboard and mouse. 

This taxonomy provides a useful way of organizing the data sources that may be useful for detection. However, there are some differences in how these terms are used in the literature. Sometimes, the distinction between paradata and metadata is not made, and they are considered as one category involving data beyond the content of the responses themselves. 

---
[[(2.1) Response Data]]
[[(2.2) Response Paradata]]
[[(2.3) Response Metadata]]
[[(3) Methods for Detection]]
