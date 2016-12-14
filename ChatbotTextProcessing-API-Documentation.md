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
      "acronym", "part-of-speech", "examples", "error"
    ],
    "properties": {
      "acronym": {
        "type": "string"
      },
      "part-of-speech": {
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
