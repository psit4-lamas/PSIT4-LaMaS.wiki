All our data is stored on the _Google's Firebase_ infrastructure.
The data is saved as JSON documents in a NoSQL cloud database, _Cloud Firestore_. Videos and other uploaded files are stored on _Cloud Storage_ and our LaMaS web application is hosted on _Cloud Hosting_.

## Subject content
The content of subjects is saved in the _Cloud Firestore_ collection "subjects". For every subject a document is created, which consists of the following fields:
- assignedTutors (array)
- averageRating (float)
- grades (map)
- lectures (map)
- subject_id (string)
- subject_name (string)
- subject_rates (map)
- comments (collection)

### Lectures
In the lectures map we store information to each lecture, including videos and exercise materials references to their _Cloud Storage_ locations.

### Comments
"comments" are saved as a _Cloud Firestore_ sub-collection. For each comment a new document is created in this subcollection. 

## Users
In the _Cloud Firestore_ "user" collection we save additional information about users, that are not included in _Firebase Auth_ functionality. At the moment, this is only used to store the user's role. This information is saved in a array.

### Files uploaded
Files are saved in the "files" folder in _Firebase Storage_. Each file is referenced from the lectures node of a subject in _Cloud Firestore_.
