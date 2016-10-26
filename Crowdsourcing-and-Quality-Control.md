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


### Quality Control

We rely on the crowd to control quality of the annotation requests and the videos. If researchers have highlighted meaningless text and made a request, the community can report such requests and have it removed. 

We use to use a simple formula to allow researchers to hide meaningless text. We allocate a parameter `understand_count` which increments every time a report is made. When it reaches more than `3`, we hide the text from the user. We chose `3` since it is very unlikely for many users to falsely report the text when it is useful. The following screenshot shows how annotations can be reported:

![reportAnnotation](https://s20.postimg.org/ou3ortnj1/report_Anntoation.png)

Similarly, the community can control quality of videos by upvoting, downvoting, or reporting them. We use a simple formula to allow the community to remove videos unrelated to the text. We allocate have 3 parameters: `flags`, `upvotes`, and `downvotes`. These are incremented every time a report, upvote or downvote is made.

There are two requirements that both must be satisfied in order to hide the video. The first requirement is when the reports/flags reach a number greater than 3. 
The second requirement is that `upvotes < downvotes + 2*flags`. 
The following screenshot shows interface for playing and evaluating a video:

![reportVideo](https://s20.postimg.org/m1ah7sn6l/report_Video.png)

The reason we have these two requirements is so that we don't remove the video due to invalid reports by a person even when there are a lot of upvotes.(@Whoever add screenshot)