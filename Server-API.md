# Server API

This page documents the calls you can make to the server. The format of the calls below is as follows:

**URL [METHOD] -- Headers -- Body**  
Description  
`Response ({} indicates an empty response, otherwise it is an object with the given keys and values)`  
*Any other necessary information*

Note: If METHOD is not given, you may assume it is GET

## Serving Pages

Note: You may alter these to point to your own pages

**/ -- None -- None**  
Serves the base page for the Metadata Map  
`{}`

**/end -- None -- None**  
Serves the ending page for the Metadata Map  
`{}`

## User Administration

**/uuid -- None -- None**  
This endpoint gives the user a UUID for use with future calls.  
`{'id': new UUID}`

**/removeuser -- {'uuid': The UUID of the user to remove} -- None**  
This endpoint removes a user's information from the server, making the UUID unusable.  
`{}`

## Using Documents

**/labeldoc [POST] -- {'uuid': The UUID of the user} -- {'doc_number': Number of the document to label, 'label_x': Label of the document (x-axis), 'label_y': Label of the document (y-axis)}**  
This endpoint labels a document with the given label_x and label_y for the specified user.  
`{'topics': Expected topics of the document if the model is trained, nothing otherwise}`

**/getdoc -- {'uuid': The UUID of the user} -- None**  
This endpoint gets the next document for this user to label.  
`{'document': Text of the document,`  
 `'doc_number': Number of the document,`  
 `'doc_title': Title of the document,`  
 `'predicted_label_x': Predicted label of the document (x-axis),`  
 `'predicted_label_y': Predicted label of the document (y-axis),`  
 `'uncertainty_x': Uncertainty in the predicted label (x-axis),`  
 `'uncertainty_y': Uncertainty in the predicted label (y-axis)}`

**/olddoc -- {'uuid': The UUID of the user} -- None**  
This endpoint gets all necessary information for the user in case they refresh the page.  
`{'document': Text of the document to be labeled,`  
 `'doc_number': Number of the document to be labeled,`  
 `'doc_title': Title of the document to be labeled,`  
 `'predicted_label_x': Predicted label of the document (x-axis),`  
 `'predicted_label_y': Predicted label of the document (y-axis),`  
 `'uncertainty_x': Uncertainty in the predicted label (x-axis),`  
 `'uncertainty_y': Uncertainty in the predicted label (y-axis),`  
 `'labeled_docs': All previously labeled documents,`  
 `'predicted_docs': All previous documents served when predictions were requested}`  
*'labeled_docs' and 'predicted_docs' are objects that have document numbers as their keys and information on those document numbers as their values. The format of the values is as follows:*  
`{'x': Label of this document (x-axis),`  
 `'y': Label of this document (y-axis),`  
 `'text': Text of this document,`  
 `'title': Title of this document,`  
 `'topics': Topics of this document as an array of values}`

## Using the Model

**/train -- {'uuid': The UUID of the user} -- None**  
This trains the user's model if there are enough documents labeled  
`{'trained': True if the model was trained, false otherwise,`  
 `'labeled_docs': All previously labeled documents (included only if the model trained),`  
 `'predicted_docs': All previously predicted documents (included only if the model trained)}`  
 *'labeled_docs' and 'predicted_docs' are objects that have document numbers as their keys and information on those document numbers as their values. The format of the values is as follows:*  
`{'x': Label of this document (x-axis),`  
 `'y': Label of this document (y-axis),`  
 `'text': Text of this document,`  
 `'title': Title of this document,`  
 `'topics': Topics of this document as an array of values}`

**/istrained -- {'uuid': The UUID of the user} -- None**  
This checks whether the user's model is trained or not
`{'trained': true if the model is trained, false otherwise}`

**/predictions -- {'uuid': The UUID of the user, 'num_docs': The number of documents to get predictions for} -- None**  
This takes some number of documents (given by num_docs), makes predictions for them based on the user's currently trained model, and then passes back those documents with the expected labels and topics  
`{'documents': an array of documents with necessary values}`  
*The documents array key is just an index into the array. Each value is formatted as follows:*  
`{'document': The document's text,`  
`'doc_number': The document's number,`  
`'doc_title': The document's title,`  
`'predicted_label_x': The document's predicted label (x-axis),`  
`'predicted_label_y': The document's predicted label (y-axis),`  
`'topics': The document's topic distribution (as an array of floats, one for each topic)}`

## Miscellaneous

**/vocab -- None -- None**  
This returns the vocabulary for the current dataset.  
`{'vocab': list of all vocabulary words}`