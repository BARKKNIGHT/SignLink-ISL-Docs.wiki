# `data_and_words` Function

## Description
The `data_and_words` function is used to load dataset paths and their corresponding labels based on a directory structure. Each subdirectory in the provided path is treated as a category (label), and files within the subdirectories are treated as data instances (e.g., video files). The function returns:

1. A list of tuples containing file paths and their associated label indices.
2. A list of category names corresponding to the label indices.
3. A dictionary mapping category names to label indices.

---

## Parameters
- **`path`** (`str`):  
  The root directory containing the dataset, organized into subdirectories where each subdirectory represents a category.

---

## Returns
- **`data`** (`list of tuples`):  
  A list where each element is a tuple.  
  - The first element is the file path (`str`) to a data instance (e.g., video file).  
  - The second element is the label index (`int`) corresponding to the category.

- **`words_list`** (`list of str`):  
  A list of category names (words) derived from subdirectory names.  
  The index of each word in this list represents its label index.

- **`words_dict`** (`dict`):  
  A dictionary mapping category names (`str`) to their respective label indices (`int`).

---

## Example
Given the following directory structure:
```
        path/
        ├── cat1/
        │   ├── video1.mp4
        │   ├── video2.mp4
        ├── cat2/
        │   ├── video3.mp4
        │   ├── video4.mp4
```

Calling the function:
```python
data, words_list, words_dict = data_and_words("path")
```
---
```
 data = [
    ('path/cat1/video1.mp4', 0),
    ('path/cat1/video2.mp4', 0),
    ('path/cat2/video3.mp4', 1),
    ('path/cat2/video4.mp4', 1)
]
```
---
```
words_list = ['cat1', 'cat2']
words_dict = {'cat1': 0, 'cat2': 1}
```