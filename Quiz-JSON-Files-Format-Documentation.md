# JSON File Format Documentation

This document describes the format of the JSON files used for the questions in our application. There are three types of questions: `draganddrop`, `multiplechoice` and `completeblankspace`. Their structures are detailed below.

## General Format

### Common Structure

Question types share a general structure with some attributes specific to each type:

```json
{
    "draganddrop": [],
    "multiplechoice": [],
    "completeblankspace": []
}

```

### Common Attributes

- **title**: Title of the question.
- **blocks**: List of blocks that contains information and questions.
- **answers**: List of possible answers.


## `Draganddrop` type
This question type allows you to drag and drop items into specific blanks to complete a task.

```json
{
    "draganddrop": [
        {
            "title": "Select the correct answer",
            "multipleResponses": true,
            "multipleResponseVariant": true,
            "blocks": [
                {
                    "type": "info",
                    "text": "Informational text about the question."
                },
                {
                    "type": "question1",
                    "correctValue": "valor_correcto",
                    "text": "Question text with a blank space ___"
                },
                {
                    "type": "question2",
                    "correctValue": "valor_correcto",
                    "text": "Question text with a blank space ___"
                }
            ],
            "answers": [
                {
                    "text": "reply",
                    "correctType": "question1"
                },
                {
                    "text": "reply",
                    "correctType": "question2"
                }
            ]
        }
    ]
}
```


### Description of Attributes

- **title**: Title of the question.
- **multipleResponses**: If multiple responses are allowed (true/false).
- **multipleResponseVariant**: Multiple response variant (true/false).
- **blocks**: List of blocks that make up the question.
  - **type**: Block type (`info`, `question1`, `question2`, etc.).
  - **text**: Text of the block.
  - **correctValue**: Correct value that must be dragged into the blank.
- **answers**: List of possible answers.
  - **text**: Text of the answer.
  - **correctType**: Type of question to which the correct answer corresponds.


## `multiplechoice` type
This type of question presents several options and the user must select the correct one.

```json


    "multiplechoice": [
        {
            "title": "Select the correct answer",
            "blocks": [
                {
                    "type": "info",
                    "text": "Which of the following is a float?"
                }
            ],
            "answers": [
                {
                    "text": "None",
                    "correct": true
                },
                {
                    "text": "100",
                    "correct": false
                }
            ]
        }
    ]
}
```


#### Description of Attributes
- **title**: Title of the question.
- **blocks**: List of blocks that make up the question.
  - **type**: Block type (`info`, etc.).
  - **text**: Text of the block.
- **answers**: List of possible answers.
  - **text**: Text of the answer.
  - **correct**: Indicates whether the answer is correct (true/false).


## Type `completeblankspace`
This question type presents a code with blank spaces that the user must fill in correctly.

```json

{
    "completeblankspace": [
        {
            "title": "Select the correct answer",
            "blocks": [
                {
                    "type": "info",
                    "text": "What is the output of this code if the user enters `42` as input?"
                },
                {
                    "type": "Console",
                    "text": "Python 3.11.2 (Feb 7 2023, 16:38:35) [MSC v.1934 64 bit (AMD64)] on win32\nType \"help\", \"copyright\", \"credits\" or \"license\" for more information.\n\nage = int(input())\nprint(age+8)"
                }
            ],
            "answers": [
                {
                    "text": "8",
                    "correct": false
                },
                {
                    "text": "42",
                    "correct": false
                },
                {
                    "text": "50",
                    "correct": true
                }
            ]
        }
    ]
}

```
### Description of Attributes
- **title**: Title of the question.
- **blocks**: List of blocks that make up the question.
  - **type**: Block type.
    - **info**: A block of normal information that provides context or details about the question.
    - **Console**: Block that simulates a programming console where you can view the code in execution.
  - **text**: Text of the block.
- **answers**: List of possible answers.
  - **text**: Text of the answer.
  - **correct**: Indicates whether the answer is correct (true/false).





