#API Documentation

##End Points

| End Point     | HTTP Method       | Description | Example |
| :-------------: |:-------------:| :-------------:| :-------------:|
| annotations | GET | Gets a set of annotations. There options are to filter by question id or answer id | /api/annotations?answer_id=3|
| annotations | POST | Creates a new annotation | /api/annotations |
| annotation | GET | Gets a particular annotation based on id | /api/annotation/3 |
| annotation | POST | Increments the parameter understand_count of an annotation | /api/annotation/3/understand_count |
| videos | GET  | Gets a set of videos. Can filter by id | /api/videos |
| videos | POST  | Creates a new video. | /api/videos |
| video | GET  | Gets a particular video based on id  | /api/video/3 |
| video | POST | Increments flags of an annotation  | /api/video/3/flag |
| video | POST | Increments upvotes of an annotation  | /api/video/3/upvote |
| video | POST  | Increments downvotes of an annotation  | /api/video/3/downvote |
| video | PUT | Updates a video | /api/video/3 |
| tasks | GET  | Gets all tasks  | /api/tasks/ |
| tasks | POST  | Creates a task, as well as an associated annotation  | /api/tasks |
| task | GET  | Gets tasks with a particular id  | /api/task/3 |

##Examples

### Create an Annotation

**Request**: POST /api/annotations

| Parameter     | Description       | Example  |
| :-------------: |:-------------:| :-------------:|
| question_id     | question of the annotation | 12345678 |
| answer_id     | answer of the annotation      | 87654321 |
| keyword | highlighted keyword     |   django internals |
| videos*| a list of videos as a string  |  "['external_id':12, 'keyword':4YCnpXqFjgM]" |
  *_optional_


**Response**:
```javascript
HTTP 201 Created
  Allow: GET, POST, HEAD, OPTIONS
  Content-Type: application/json
  Vary: Accept

{
    "id": 138,
    "question_id": 12345678,
    "answer_id": 87654321,
    "videos": [],
    "keyword": "testKeyword",
    "understand_count": 0
}
```
### Create a Video

**Request**: POST /api/videos 

| Parameter     | Description       | Example  |
| :-------------: |:-------------:| :-------------:|
| external_id | youtube id of a video | 4YCnpXqFjgM |
| annotation_id | foreign key id to annotation | 4 |
| description(optional) | A string describing video | "Explanation" |
| starttime(optional) | start time of video | "2m30s" |


**Response**:
```javascript
HTTP 201 Created
  Allow: GET, POST, HEAD, OPTIONS
  Content-Type: application/json
  Vary: Accept

{
    "id": 15,
    "external_id": "4YCnpXqFjgM",
    "annotation_id": 4,
    "downvotes": 0,
    "upvotes": 0,
    "flags": 0,
    "start_time": "",
    "description": "Explanation"
}
```
### Create a Task

**Request**: POST /api/tasks

| Parameter     | Description       | Example  |
| :-------------: |:-------------:| :-------------:|
| question_id | question of the annotation | 12345678 |
| answer_id | answer of the annotation | 87654321 |
| keyword | highlighted keyword | django internals |
| annotation_url | url of where annotation is (with question and answer id) | www.stackannotator.com/#question/12345678/87654321/... |
| task_type | type of video request; explanation(0), tutorial(1) or usage(2) | 1 |


**Response**:

```javascript
HTTP 201 Created
  Allow: GET, POST, HEAD, OPTIONS
  Content-Type: application/json
  Vary: Accept  
{
    "id": 410,
    "tweet_id": "791129182008909825",
    "task_type": 1,
    "annotation": 1374,
    "created_on": "2016-10-26T04:07:50.362637Z",
    "checked_on": "2016-10-26T04:07:50.362637Z"
}
```