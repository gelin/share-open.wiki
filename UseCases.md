# Share Opened

## Input Intent

Action: ACTION_VIEW  
Data: URI of some file or content  
Data MIME Type: represents the opened content  

## Output Intent

Action: ACTION_SEND  
Extras and Data MIME Type have two cases:

1. EXTRA_TEXT: a link text  
   Data MIME Type: "text/plain"
   
2. EXTRA_STREAM: URI of the file or content   
   Data MIME Type: represents the sharing content

## Input Intent Data URI schema is http, https, ftp, mailto, urn

### Share as Link

The URI is treated as a link text.  
The Text Output Intent is applied: `EXTRA_TEXT = InputIntent.URI.toString(), Type = "text/plain"`

### Share as File

If there is a known MIME Type for the Data.  
The URI is treated as the address of the file or content to be shared.  
The Stream Output Intent is applied: `EXTRA_STREAM = InputIntent.URI, Type = InputIntent.Type`  
  
## Input Intent Data MIME Type is "text/plain"
  
There are two options:

### Share as Link  
  
The URI is treated as a link text.  
The Text Output Intent is applied: `EXTRA_TEXT = InputIntent.URI.toString(), Type = "text/plain"`

### Share as File

The URI is treated as the address of the file or content to be shared.  
The Stream Output Intent is applied: `EXTRA_STREAM = InputIntent.URI, Type = InputIntent.Type`

TODO: Should the text file be shared as EXTRA_TEXT? (Requires to read the content by URI).

## Input Intent Data MIME Type is "\*/\*" (all other cases)

### Share as File

The URI is treated as address of the file or content to be shared. Typically it has "file" or "content" schema.  
The Stream Output Intent is applied: `EXTRA_STREAM = InputIntent.URI, Type = InputIntent.Type`

# Open Shared

## Input Intent

Action: ACTION_SEND  
Data MIME Type and Extras have three cases:

1. Data MIME Type: "text/plain"  
   EXTRA_TEXT: contains a link text OR a text file content
     
2. Data MIME Type: "text/plain"  
   EXTRA_STREAM: contains a link OR points to a text file     
   
3. Data MIME Type: "*/*" (not "text/plain")  
   EXTRA_STREAM: URI of a file content    

## Output Intent

Action: ACTION_VIEW  
Data: URI of some file or content to be directly opened  
Data MIME Type: represents the opening content  

## Input Intent Data MIME Type is "text/plain"

There are four options:

### Open as Link

The intent has EXTRA_TEXT and it is treated as a link text.  
The text is scanned to find the first URI in it.  
The content type of the found URI is unknown.  
The Output Intent is formed as `Data = findURI(InputIntent.EXTRA_TEXT), Type = null`.

### Open as Link

The intent has EXTRA_STREAM and it is treated as a text file containing a link text.  
The file is read and it's content is scanned to find the first URI in it.  
The content type of the found URI is unknown.  
The Output Intent is formed as `Data = findURI(readFile(InputIntent.EXTRA_STREAM)), Type = null`.

### Open as File    
    
The intent has EXTRA_TEXT and it is treated as a text file.  
The EXTRA_TEXT is saved into a temporary record in a content provider.    
The Output Intent is formed as `Data = URI of the temp record, Type = "text/plain"`.

### Open as File    
    
The intent has EXTRA_STREAM and it is treated as a link to a text file.  
The Output Intent is formed as `Data = InputIntent.EXTRA_STREAM, Type = InputIntent.Type`

## Input Intent Data MIME Type is "*/*" (all other cases)   

### Open as File   
   
EXTRA_STREAM of the InputIntent contains URI of a file or content.    
The Output Intent is formed as `Data = InputIntent.EXTRA_STREAM, Type = InputIntent.Type`.