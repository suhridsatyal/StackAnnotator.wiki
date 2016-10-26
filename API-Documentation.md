#API Documentation

##End Points

| End Point     | HTTP Method       | Description | Example |
| :-------------: |:-------------:| :-------------:| :-------------:|
| annotations | GET | Gets a set of annotations. There options are to filter by question id or answer id | /api/annotations?answer_id=3|
| annotations | POST | Creates a new annotation | /api/annotations |
| annotation | GET | Gets a particular annotation based on id | /api/annotation/3 |
| videos | GET  | Gets a set of videos. Can filter by id | /api/videos |
| videos | POST  | Creates a new video. | /api/videos |
| video | GET  | Gets a particular of videos based on id  | /api/video/3 |
| video | PUT  | Gets a set of videos  | /api/video |
| tasks | GET  | Gets all tasks  | /api/tasks/ |
| tasks | POST  | Creates a task  | /api/tasks |
| task | GET  | Gets tasks with particular id  | /api/task/3 |

Sample data required to create a annotation:

| Parameter     | Description       | Example  |
| :-------------: |:-------------:| :-------------:|
| question_id     | question of the annotation | 1 |
| answer_id     | answer of the annotation      |   2 |
| keyword | highlighted keyword     |   django internals |
| understand_count | counter for how many people didn't understand the annotation  | 2 |

Sample data required to create a video:

| Parameter     | Description       | Example  |
| :-------------: |:-------------:| :-------------:|
| external_id | youtube id of a video | 4YCnpXqFjgM |
| annotation_id | foreign key to annotation | 
| downvotes | downvotes for a video  |  15 |
| upvotes | upvotes for a video  |  2 |
| flags | amount of flags for a video |  1 |
| description | description of video  | a good video |

Sample data required to create a task:

| Parameter     | Description       | Example  |
| :-------------: |:-------------:| :-------------:|
| question_id     | question of the annotation | 1 |
| answer_id     | answer of the annotation      |   2 |
| keyword | highlighted keyword     |   django internals |
| annotation_url | url of where annotation is (with question and answer id)  | www.stackannotator.com/#question/12345678/87654321/...  |
| task_type | type of video request; explanation(0), tutorial(1) or usage(2) | 1 |
