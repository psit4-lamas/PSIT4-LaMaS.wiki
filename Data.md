All our data is also stored on Google's Firebase infrastructure.
Data is saved as json objects in the nonsql database Cloud Firestore, videos and other uploaded files are stored on Cloud Storage and our web application is hosted on Cloud Hosting.

## subject content
The content of subjects is saved in the collection "subjects". For every subject a document is created that consists of the following elements:
- assignedTutors (array)
- averageRating (float)
- grades (map)
- lectures (map)
- subject_id (string)
- subject_name (string)
- subject_rates (map)
- comments (collection)

### Lectures
In the lectures map we store information to each lecture, including videos and exercise materials.

### Comments
Comments are saved in a subcollection. For each comment a new document is created in this subcollection. 

## Users
In the user collection we save additional information to users, that are not included in Firebase Auth-Functionality. At the moment this is only the information which roles a user has. This information is saved in a array.

### Files under Firebase Storage
Files are saved in the Firebase Storage in the files folder. Each file is referenced in the Firestore database in the lectures node of a subject.

