# Keyword reference for the exam YAML file

This document lists the configuration options for an exam YAML file

- For the basics of the YAML syntax, follow [this link](https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html)
- To view a YAML template containing _all keywords_ follow [this link](YAML-template).
- To view a more "realistic" example of an exam YAML file with more meaningful content, see the [YAML example](YAML-example)

## Keywords

An exam YAML configuration includes:

- **[Global keywords](#global-keywords)** that configure the exam basic data:

  | Keyword                   | Description |
  |---------------------------|:------------|
  | [`[question ID]`](#question-id)     | A number representing a question of the exam. |
  | [`course code`](#course-code)     | Official exam course code. |
  | [`alternative codes`](#alternative-codes)     | Official alternative codes for the exam course. |
  | [`course name`](#course-name)     | Official name of the exam course. |
  | [`begins`](#begins)     | Date and time when the exam will begin. |
  | [`ends`](#ends) (deprecated)     | Date and time when the exam will end. |
  | [`duration`](#duration)     | Official exam duration, not including file upload time. |
  | [`upload time`](#upload-time)     | Ddditional time given to upload answers for the exam. |
  | [`extensions`](#extensions)     | List of students who have extensions, with corresponding extra time. |
  | [`rubric`](#rubric)     | Set of instructions or rules for the student to undertake the exam. |
  | [`labelled subparts`](#labelled-subparts)       | Flag to show/hide labels for question [subparts](#subpart-keywords). |
  
- **Questions** configured with [question keywords](#question-keywords):<a name="question-keyword-list"></a>

  | Keyword                                     | Description |
  | :-------------------------------------------|:------------|
  | [`[part ID]`](#part-id)     | A letter representing a part of the current question. |
  | [`title`](#title)                  | The question title. |
  | [`instructions`](#instructions)    | General instructions for the student about the question. |
  | [`show part weights`](#show-part-weights)   | Flag to show/hide information about part weights for the question. |
  
- **Parts** of a question, configured with [part keywords](#part-keywords):<a name="part-keyword-list"></a>

  | Keyword                                       | Description |
  | :---------------------------------------------|:------------|
  | [`[section ID]`](#section-id)     | A Roman number representing a section of the current part. |
  | [`instructions`](#part-instructions)          | General instructions for the student about the part. |
  | [`show subpart weights`](#show-subpart-weights)  | Flag to show/hide information about subpart weights for the part. |

- **Sections** of a part (also called **subparts**), configured with [section keywords](#section-keywords):<a name="section-keyword-list"></a>

  | Keyword                                     | Description |
  | :-------------------------------------------|:------------|
  | [`instructions`](#section-instructions)     | General instructions for the student about the section. |
  | [`maximum mark`](#maximum-mark)             | Maximum mark which can be assigned to the section. |
  | [`tasks`](#tasks)                           | List of tasks to be undertaken by the student to complete the section. |
  | [`tasks:task`](#taskstask)                  | Specific task to be undertaken by the student to complete the section. |

  
- **Tasks** of a section, configured with [task keywords](#task-keywords):<a name="task-keyword-list"></a>

  | Keyword                                     | Description |
  | :-------------------------------------------|:------------|
  | [`type`](#type)                             | The type of task. |
  | [`choices`](#choices)                       | The list of choices for tasks which include a choice. |
  | [`answer`](#answer)                       | The right answer for the task (used for auto-marking procedures). |

  
## Global keywords

### `[question ID]`

This is a number, starting from `1`, identifying a question of the exam.

**Keyword type**: Global keyword.

**Example of `[question ID]`**:

```yaml
1:
  title: Reasoning About Haskell Programs
  instructions: for the next tasks, consider the Haskell program below. [...]
  ...
```

**Related topics**:
- List of all [question keywords](#question-keyword-list).
- The [`[part ID]`](#part-id) keyword.
- The [`[section ID]`](#section-id) keyword.

### `course code`
This indicates the official exam course code.

**Keyword type**: Global keyword.

**Possible inputs**: a string with the course code.

**Example of `course code`**:

```yaml
course code: 70055
```

**Additional details**: Alternative codes can also be provided if needed, using the [`alternative codes`](#alternative-codes) keyword.

### `alternative codes`
This lists all the alternative official exam course codes, apart from the main one already specified using [`course code`](#course-code).

**Keyword type**: Global keyword.

**Possible inputs**: a list of strings with alternative course codes.

**Example of `alternative codes`**:

```yaml
alternative codes:
  - 67890
  - abcde
  - xy123
```

**Related topics**: The [`course code`](#course-code) keyword.

### `course name`
This indicates the official exam course name.

**Keyword type**: Global keyword.

**Possible inputs**: a string with the course name.

**Example of `course name`**:

```yaml
course name: Python Programming
```

**Related topics**: The [`course code`](#course-code) keyword.

### `begins`
This indicates the official start date and time of the exam.

**Keyword type**: Global keyword.

**Possible inputs**:

A date and time for the beginning of the exam. The date and time must be in the **UTC** time zone. 

In particular, it must have the following format:
```
yyyy-mm-ddThh:mm:ssZ
```
where `T` separates the date from the time of the day, and `Z` is the UTC time zone.

**Example of `begins`**:  

Exam that begins on 10/01/2022 at 10am UTC time (or GMT).
```yaml
begins: 2022-01-10T10:00:00Z
```

Exam that begins on 10/01/2022 at 2pm BST time (summer time, note the one hour difference with UTC).
```yaml
begins: 2022-01-10T13:00:00Z
```

**Additional details**: The formate used for date and time is a particular case of [ISO 8601 format](https://en.wikipedia.org/wiki/ISO_8601). But note that the other ISO 8601 formats are currently unsupported. In particular, the time zone must always be **UTC**, which means that in summer the **BST** time zone _cannot_ be used.

**Related topics**:
- The [`ends`](#ends) keyword (deprecated).
- The [`duration`](#duration) keyword.
- The [`upload time`](#upload-time) keyword.
- The [ISO 8601 format](https://en.wikipedia.org/wiki/ISO_8601).

### `ends`
**Note:** this is now **deprecated**. Use [`duration`](#duration) instead.

This indicates the official end date and time of the exam.

**Keyword type**: Global keyword.

**Possible inputs**:

A date and time for the end of the exam. The date and time must be in the **UTC** time zone. 

In particular, it must have the following format:
```
yyyy-mm-ddThh:mm:ssZ
```
where `T` separates the date from the time of the day, and `Z` is the UTC time zone.

**Example of `ends`**:  

Exam that ends on 10/01/2022 at 12pm UTC time (or GMT).
```yaml
ends: 2022-01-10T12:00:00Z
```

Exam that ends on 10/01/2022 at 4pm BST time (summer time, note the one hour difference with UTC).
```yaml
ends: 2022-01-10T15:00:00Z
```

**Additional details**: The formate used for date and time is a particular case of [ISO 8601 format](https://en.wikipedia.org/wiki/ISO_8601). But note that the other ISO 8601 formats are currently unsupported. In particular, the time zone must always be **UTC**, which means that in summer the **BST** time zone _cannot_ be used.

**Related topics**:

- The [`duration`](#duration) keyword.
- The [`upload time`](#upload-time) keyword.
- The [`begins`](#ends) keyword.
- The [ISO 8601 format](https://en.wikipedia.org/wiki/ISO_8601).

### `duration`

This indicates the official duration of the exam.

**Keyword type**: Global keyword.

**Possible inputs**: The duration of the exam **in minutes**.

**Example of `duration`**:

```yaml
duration: 130
```

**Additional details**: 

- The duration should not include the _upload time_. The duration of the upload time must be specified using keyword [`upload time`](#upload-time).
- Currently we only support a duration expressed in _minutes_ (but this may change in the future). Therefore, for longer assessments like courseworks, the overall duration must always be converted in minutes (e.g. 2 days corresponds to 2*24*60=2880 minutes).

**Related topics**:

- The [`begins`](#begins) keyword.
- The [`upload time`](#upload-time) keyword.

### `upload time`

This indicates the additional time given to upload answers, usually for exams where file upload is used.

**Keyword type**: Global keyword.

**Possible inputs**: The duration of upload time **in minutes**.

**Example of `upload time`**:

```yaml
upload time: 15
```

**Additional details**: 

- Currently we only support the upload time expressed in _minutes_ (but this may change in the future).

**Related topics**:

- The [`begins`](#begins) keyword.
- The [`duration`](#duration) keyword.

### `extensions`

This keyword identifies all students who have time extensions, with corresponding extra time.

This is represented by two lists, one for [extra writing time](#extensionswriting) and one for [extra upload time](#extensionsupload).

**Keyword type**: Global keyword.

**Possible inputs**: The `extensions` subkeys:

- [`extensions:writing`](#extensionswriting)
- [`extensions:upload`](#extensionsupload)

#### `extensions:writing`

Use `extensions:writing` to list all students having extra time for writing (not including upload), with the corresponding amount of extra time.

**Possible inputs**: pairs of student usernames and corresponding extra time expressed **in minutes** and ending with the  `minutes` keyword.

**Example of `extensions:writing`**:

```yaml
extensions:
  writing:
    ac4014: 37 minutes
    ip914: 24 minutes
    jsbailey: 10 minutes
```

**Related topics**:

- The [`begins`](#begins) keyword.
- The [`duration`](#duration) keyword.
- The [`extensions`](#extensions) keyword.
- The [`extensions:upload`](#extensions:upload) subkey.

#### `extensions:upload`

Use `extensions:upload` to list all students having extra time for uploading (in particular for file-upload based assessments), with the corresponding amount of extra time.

**Possible inputs**: pairs of student usernames and corresponding extra time expressed **in minutes** and ending with the  `minutes` keyword.

**Example of `extensions:upload`**:

```yaml
extensions:
  upload:
    ac4014: 37 minutes
    ip914: 24 minutes
    jsbailey: 10 minutes
```

**Related topics**:

- The [`begins`](#begins) keyword.
- The [`duration`](#duration) keyword.
- The [`extensions`](#extensions) keyword.
- The [`extensions:writing`](#extensions:writing) subkey.

### `rubric`

This keyword is used to provide a set of instructions or rules for the student to undertake the exam.

**Keyword type**: Global keyword.

**Possible inputs**: The `rubric` subkeys:

- [`rubric:instructions`](#rubricinstructions)
- [`rubric:questions to answer`](#rubricquestions-to-answer)

#### `rubric:instructions`

This contains the general instructions which will be shown to the student to correctly undertake the assessment.

**Keyword type**: Global keyword.

**Possible inputs**: A text with the instructions for the student.

**Example of `rubric:instructions`**:

```yaml
rubric:
  instructions: |
    * Refer to the pdf question paper for instructions and full questions.
    * You can make changes to your answers as many times as you like before the deadline; only your final submission will be marked.
```

#### `rubric:questions to answer`

This is the number of questions the students is required to answer for the assessment (it can be less than the total number of questions).

**Keyword type**: Global keyword.

**Possible inputs**: A positive integer.

**Example of `rubric:questions to answer`**:

```yaml
rubric:
  questions to answer: 3
```


### `labelled subparts`

This style option indicates whether labels (Roman numbers) for subparts should be shown or hidden to the student.

**Keyword type**: Global keyword.

**Possible inputs**:

- `true` or `false`. If keyword is not used, then the default assumption is `false`.

**Example of `labelled subparts`**:

```yaml
labelled subparts: true
```
<details>
<summary><strong>Appearance</strong></Summary>
![image](uploads/6e27d8f6a6a562b74aacaf76436ecc4e/image.png)
</details>

## Question keywords

### `[part ID]`

This is a single letter, starting from `a`, identifying a part of the current question.

**Keyword type**: Question keyword.

**Example of `[part ID]`**:

```yaml
1:
  title: Reasoning About Haskell Programs
  a:
    instructions: For the next tasks, consider the Haskell program below.
...
```

**Related topics**:
- List of all [part keywords](#part-keyword-list).
- The [`[question ID]`](#question-id) keyword.

### `title`

This is the title of the current question.

**Keyword type**: Question keyword.

**Possible inputs**: A string with the question title.

**Example of `title`**:

```yaml
2:
  title: Reasoning About Haskell Programs
```

**Related topics**:
- The [`instructions`](#instructions) keyword.

### `instructions`

This includes the instructions for the student to work on the current question.

**Keyword type**: Question keyword.

**Possible inputs**: A text with the instructions for the current question.

**Example of `instructions`**:

```yaml
3:
  instructions: For the next tasks, consider the Haskell program below.
```

**Related topics**:
- The [`title`](#title) keyword.

### `show part weights`

This style option indicates whether weights of each part of the current question should be shown to the student.

**Keyword type**: Question keyword.

**Possible inputs**:

- `true` or `false`. If keyword is not used, then the default assumption is `true`.

**Example of `show part weights`**:

```yaml
4:
  show part weights: true
```
<details>
<summary><strong>Appearance</strong></Summary>
![image](uploads/7a1a36bc48561765df76b8d55bbdbd48/image.png)
</details>

**Related topics**:
- The [`show subpart weights`](#show-subpart-weights) keyword.


## Part keywords

### `[section ID]`

This is a Roman number, starting from `i`, identifying a section (or subpart) of the current part.

**Keyword type**: Part keyword.

**Example of `[section ID]`**:

```yaml
1:
  a:
    i:
      instructions: For the next tasks, consider the Haskell program below.
...
```

**Related topics**:
- List of all [section keywords](#section-keyword-list).
- The [`[question ID]`](#question-id) keyword.
- The [`[part ID]`](#part-id) keyword.

### `instructions`<a name="part-instructions"></a>

This includes the instructions for the student to work on the current part.

**Keyword type**: Part keyword.

**Possible inputs**: A text with the instructions for the current part.

**Example of `instructions`**:

```yaml
1:
  a:
    instructions: For the next tasks, consider the Haskell program below.
```

**Related topics**:
- The [`instructions`](#instructions) question keyword.

### `show subpart weights`

This style option indicates whether weights of each section (or subpart) of the current part should be shown to the student.

**Keyword type**: Question keyword.

**Possible inputs**:

- `true` or `false`. If keyword is not used, then the default assumption is `false`.

**Example of `show subpart weights`**:

```yaml
1:
  a:
    show subpart weights: true
```
<details>
<summary><strong>Appearance</strong></Summary>
![image](uploads/b76440e66445da5c5cf8f5ca235e6f8a/image.png)
</details>

**Related topics**:
- The [`show part weights`](#show-part-weights) keyword.

## Section keywords

### `instructions`<a name="section-instructions"></a>

This includes the instructions for the student to work on the current section.

**Keyword type**: Section keyword.

**Possible inputs**: A text with the instructions for the current section.

**Example of `instructions`**:

```yaml
1:
  a:
    i:
      instructions: For the next tasks, consider the Haskell program below.
```

**Related topics**:
- The [`instructions`](#instructions) question keyword.
- The [`instructions`](#part-instructions) part keyword.

### `maximum mark`

This is the maximum mark which can be assigned to the student for the current section.

**Keyword type**: Section keyword.

**Possible inputs**: A positive integer.

**Example of `maximum mark`**:

```yaml
1:
  a:
    i:
      maximum mark: 8
```

### `tasks`

This is a list of all the tasks the student can undertake in the current section.

**Keyword type**: Section keyword.

**Possible inputs**: A list of [`task`](#task) subkeys.

**Example of `tasks`**:

```yaml
1:
  a:
    i:
      tasks:
      - task: ...
      - task: ...
      - task: ...
      ...
```

**Related topics**:
- The [`task`](#task) keyword.
- List of all [task keywords](#task-keyword-list).

### `tasks:task`

This keyword represents a single task, and has information about specific instructions for the student to complete it, the task type and the options available for the student.

**Keyword type**: Section keyword.

**Possible inputs**: The `task` subkeys, which correspond to the [`task keywords`](#task-keyword-list):

- [`type`](#type)
- [`choice`](#choice)

**Example of `task`**:

```yaml
1:
  a:
    i:
      tasks:
      - task: ...
      - task: ...
      - task: ...
      ...
```

**Related topics**:
- The [`tasks`](#tasks) keyword.
- List of all [task keywords](#task-keyword-list).

## Task keywords

### `type`

This represents the type of task.

**Keyword type**: Task keyword.

**Possible inputs**: 

All the possible task types:
- [`image`](#image)
- [`essay with [N] lines`](#essay-with-n-lines)
- [`code with [N] lines`](#code-with-n-lines)
- [`multiple choice select one`](#multiple-choice-select-one)
- [`multiple choice select several`](#multiple-choice-select-several)
- [`integer from [N] to [M]`](#integer-from-n-to-m)
- [`flag [with ornament]`](#flag-with-ornament)

The possible inputs for `type` are:
#### `image`

This represents an image upload, or a file upload in general. Supported image formats are JPG, PNG and HEIF. Other supported file types are PDF, ZIP and plain text files with extensions `.cpp`, `.h`, `.hpp`, `.py` and `.pl`, representing source code files for coding tasks. 

**Example of `type:image`**:

```yaml
tasks:
  - task: "Draw Darth Vader's helmet:"
          type: image
```

#### `essay with [N] lines`

This represents a text area for an answer in plain text, where N is the height of the text area in terms of number of lines.

**Example of `type:essay with [N] lines`**:

```yaml
tasks:
  - task: "What's the **best** lightsaber EVER, and why have you just thought of Darth Maul's double lightsaber?"
          type: essay with 3 lines
```

#### `code with [N] lines`

This represents a text area to type code or pseudo-code to complete coding tasks. The code will be rendered as _monospaced_ to properly support indentation.

**Example of `type:code with [N] lines`**:

```yaml
tasks:
  - task: "Write the QuickSort algorithm in pseudo-code below."
          type: code with 10 lines
```

#### `multiple choice select one`

This represents a multiple choice question where the students has to select _**only one**_ answer among the options provided. The options are represented using the [`choices`](#choices) keyword.

**Note:** This task can also support auto-marking, by using the [`answer`](#answer) keyword.

**Example of `type:multiple choice select one`**:

```yaml
      tasks:
        - task: "Which of the following animals is a feline?"
          type: multiple choice select one
          choices:
            ...
          answer:
            ...
```

**Related topics:**
- The [`choices`](#choices) keyword.
- The [`answer`](#answer) keyword.

#### `multiple choice select several`

This represents a multiple choice question where the students can select _**multiple**_ answers among the options provided. The options are represented using the [`choices`](#choices) keyword.

**Note:** This task can also support auto-marking, by using the [`answer`](#answer) keyword.

**Example of `type:multiple choice select several`**:

```yaml
      tasks:
        - task: "Which of the following animals are felines?"
          type: multiple choice select several
          choices:
            ...
          answer:
            ...
```

**Related topics:**
- The [`choices`](#choices) keyword.
- The [`answer`](#answer) keyword.

#### `integer from [N] to [M]`

This represents a task where the student is required to provide an integer number, e.g. as a result of a calculation or the execution of an algorithm. Placeholders N and M are integer values representing an optional lower bound and an optional upper bound respectively.

**Example of `type:integer from [N] to [M]`**:

```yaml
      tasks:
        - task: "What is the smallest prime number between 400 and 500?"
          type: integer from 400 to 500
```

#### `flag [with ornament]`

This represents a numeric flag. The ornament (displayed as curly braces around the input field) is optional. 

**Note**: this task-type is as of today used exclusively by 60015 (Networks and Web Security).

**Example of `type:flag with ornament`**:

```yaml
tasks:
  - task: "Report the flag you found in the malicious code:"
          type: flag with ornament
```

### `choices`

This is list of options presented to the student, if the current task includes a choice between them.

**Keyword type**: Task keyword.

**Possible inputs**: list pairs of unique option IDs and the text to be shown to the student for that option.

**Note**: in order to use _auto-marking_ it is also possible to indicate how many marks are awarded (or deducted) for each answer, by using the [`answer`](#answer) keyword. 

**Example of `choices`**:

```yaml
      tasks:
        - task: "Which of the following animals is a feline?"
          type: multiple choice select one
          choices:
            - "Option1": "Dog"
            - "Option2": "Elephant"
            - "Option3": "Cat"
            - "Option4": "Crocodile"
            - "Option5": "Bee"
```

**Related topics**:
- The [`multiple choice select one`](#multiple-choice-select-one) task type.
- The [`multiple choice select several`](#multiple-choice-select-several) task type.
- The [`answer`](#answer) keyword.

### `answer`

In case auto-marking, this keyword is used to indicate the amount of marks awarded (or deducted, in case of negative score) when selecting an option in multiple choice questions. 

**Keyword type**: Task keyword.

**Possible inputs**: Dictionary where keys are unique option IDs (defined using the [`choices`](#choices) keyword) and values are _scores_, i.e. numbers indicating the amount of marks awarded for that option (or deducted, if the score is negative).

**Notes**:
- Marks can also be non-integer.
- It is not compulsory to map each option to a score. The unmapped options will have default score 0.
- The sum of all the scores must not exceed the _maximum mark_ for the current section, indicated using the [`maximum mark`](#maximum-mark) section keyword.

**Example of `answer`**:

```yaml
      tasks:
        - task: "Which of the following animals is a feline?"
          type: multiple choice select one
          choices:
            - "Option1": "Dog"
            - "Option2": "Elephant"
            - "Option3": "Cat"
            - "Option4": "Crocodile"
            - "Option5": "Bee"
          answer:
            "Option3": 4
            "Option4": 1.5
            "Option5": -2
```

**Related topics**:
- The [`multiple choice select one`](#multiple-choice-select-one) task type.
- The [`multiple choice select several`](#multiple-choice-select-several) task type.
- The [`choices`](#choices) keyword.
