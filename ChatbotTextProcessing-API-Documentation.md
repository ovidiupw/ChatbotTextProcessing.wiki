# Available routes
1. [Sentence annotation](#sentence-annotation)
2. [NLTK acronym disambiguation](#nltk-acronym-disambiguation)
3. [Language detection](#language-detection)
4. [Multilingual error response generator](#multilingual-error-response-generator)

---
## Sentence annotation
<a name="sentence-annotation"></a>
__Resource:__ ```/api/v1/nltk/sentence-annotation?sentence=$actual-sentence```

__Verb:__ ```GET```

__Response Schema:__
```javascript
  {
    "title": "Contains the XML annotated sentence that was supplied in the request or an error if something bad happens",
    "type": "object",
    "required": [ 
      "annotatedSentence", "error"
    ],
    "properties": {
      "annotatedSentence": {
        "description": "An XML document representing the processed, proofread and XML annotated input sentence",
        "type": "string"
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
__Example request:__ http://ec2-52-213-135-23.eu-west-1.compute.amazonaws.com/api/v1/nltk/sentence-annotation?sentence=Hello%20there,%20nice%20to%20meet%20you%21

---
## NLTK acronym disambiguation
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
__Example request:__ http://ec2-52-213-135-23.eu-west-1.compute.amazonaws.com/api/v1/nltk/part-of-speech?acronym=NNP

---
## Language detection
<a name="language-detection"></a>
__Resource:__ ```/api/v1/nltk//detect-language?message=$actual-value```

__Verb:__ ```GET```

__Response Schema:__
 ```javascript
  {
    "title": "Detect the language of the supplied message.",
    "type": "object",
    "required": [ 
      "language", "error"
    ],
    "properties": {
      "language": {
        "type": "string",
        "oneOf" ['cy', 'uk', 'hi', 'pa', 'es', 'fr', 'fi', 'cs', 'kn', 'te', 'no', 'vi', 'ko', 'ne', 'id', 'mr', 'bn', 'de', 'pt', 'th', 'zh-tw', 'lt', 'gu', 'ta', 'it', 'mk', 'nl', 'tr', 'lv', 'ja', 'et', 'af', 'ro', 'ca', 'en', 'hr', 'ml', 'da', 'hu', 'sl', 'pl', 'bg', 'ru', 'sk', 'zh-cn', 'sv', 'so', 'sw', 'sq', 'el', 'ar']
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
__Example request:__ http://ec2-52-213-135-23.eu-west-1.compute.amazonaws.com/api/v1/nltk/detect-language?message=Hello,%20nice%20to%20meet%20you

---
## Multilingual error response generator
<a name="error-message-generator"></a>
__Resource:__ ```/api/v1/nltk/error-message?language=$actual-value```

__Verb:__ ```GET```

__Response Schema:__
 ```javascript
  {
    "title": "Get a message containing the equivalent of 'I don't know language X', translated to language X.",
    "type": "object",
    "required": [ 
      "language", "error"
    ],
    "properties": {
      "language": {
        "type": "string",
        "oneOf" ['cy', 'uk', 'hi', 'pa', 'es', 'fr', 'fi', 'cs', 'kn', 'te', 'no', 'vi', 'ko', 'ne', 'id', 'mr', 'bn', 'de', 'pt', 'th', 'zh-tw', 'lt', 'gu', 'ta', 'it', 'mk', 'nl', 'tr', 'lv', 'ja', 'et', 'af', 'ro', 'ca', 'en', 'hr', 'ml', 'da', 'hu', 'sl', 'pl', 'bg', 'ru', 'sk', 'zh-cn', 'sv', 'so', 'sw', 'sq', 'el', 'ar']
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
__Example request:__ http://ec2-52-213-135-23.eu-west-1.compute.amazonaws.com/api/v1/nltk/error-message?language=ro

---
