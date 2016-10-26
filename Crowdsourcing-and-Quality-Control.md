We have designed our Crowdsourcing approach using Malone et. al's [work on Collective Intelligence](http://gaius.cbpp.uaa.alaska.edu/afef/CollectiveIntel.pdf). Using the perspective presented in Malone et. al's paper, we can represent the "genome" of this application in following table:

| What | Who | Why | How |
| :-----: | :-----: | :----: | :----: |
| Create Annotation | Experts on Twitter | Love | Individual Decision |
| Video Quality Control | Experts and Researchers | Love | Voting |
| Task Quality Control | Experts | Love | Voting |


When researchers select a text on an answer, they can ask for three type of Youtube videos: Tutorials, Explanation, and Demo. Our system tweets a request for such video with a shortened URL that allows experts on Stackoverflow to see the highlighted text and post a Youtube video.

The tweet has three variables: the selected text, the URL, and the request type. One key challenge is fitting all relevant details into a tweet. Since tweets have a character limit, this is not possible. Therefore the following two features are essential to ensure that we don't get bad feedback from crowd:

1. _Tweet that explains the type of request to the target community._

   Our target community is developers who follow `#stackoverflow` and `#stackannotator`

2. _Quick and easy way of providing annotation._

    For this purpose, we provide a URL that directs the user to a page where the text is highlighted. Under the highlighted text, we show an input form that allows the users to submit videos. In this form, we specify the type of video that was asked by researchers so that there is no confusion about the task.



We also rely on the crowd to control quality of annotation requests and the videos. If researchers have highlighted meaningless text and made a request, the community can report such requests and have it removed. (@Geoffrey fill in details about algorithm, add screenshot).
Similarly, the community can control quality of videos by upvoting, downvoting, or reporting them (@Geoffrey fill in details about algorithm, add screenshot).