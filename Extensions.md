**1. Paragraph Selection**

   When text on the UI is selected, the application stores the plain text as seen by the user. The data from StackOverflow, however, has DOM elements. When text encapsulated in DOM is selected, we will have the text in the backend, but not the repective DOM. This means that the frontend will not be able to show this annotation.

  The frontend shows annotation by comparing text in StackOverflow answer and the content in the backend. We can extend the frontend to show annotation despite the difficulties of having DOM elements in answer. Implementing this feature would make the system intuitive, but it was not possible to implement within the timeframe of COMP9323.

**2. Custom Description Text**

   When a text is selected, the application puts the first 6 characters in tweet. If we let the user enter a custom description keyword for selected text, we can put that description in tweet and give better context to the crowdsourcing task.

**3. Banned Phrases**

   Some tasks might be considered bad by the community because the phrase selected may not be meaningful e.g. "this is the". The application lets the community report these tasks. After 3 reports, they are removed. A possible extension could be to track such phrases and ban them i.e. future selection of such texts won't create a crowdsourcing task. Alternatively, we can use text analysis to ban some phrases and words. However, since this application is meant to be community driven, we prefer the first approach.

**4. Other extensions**

   These can include Gamification, NLP, Interactive Help, Facebook integration, etc. However, we believe the above three features will provide more value that these extensions.