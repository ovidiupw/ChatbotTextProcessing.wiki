---
<a name="acronym-to-part-of-speech"></a>
__Resource:__ ```/api/v1/nltk/part-of-speech?acronym=$actual-value```

__Verb:__ ```GET```

__Response Schema:__
 ```javascript
  {
    "title": "Get nltk part of speech based on the supplied actual-value, which is an acronym like _VBZ_, _UT_ etc.",
    "type": "object",
    "required": [ 
      "acronym", "partOfSpeech", "examples", "error"
    ],
    "properties": {
      "acronym": {
        "type": "string"
      },
      "partOfSpeech": {
        "type": "string"
      },
      "examples": {
        "type": "array",
        "items": { "type": "string" }
      },
      "error": {
        "type": "boolean"
      },
      "errorMessage": {
        "type": "string"
      },
      "errorId": {
        "type": "integer"
      }
    }
  }
  ```
---

__Example request:__ http://ec2-52-213-135-23.eu-west-1.compute.amazonaws.com/api/v1/nltk/part-of-speech?acronym=NNP
