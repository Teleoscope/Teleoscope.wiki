Posts to be imported should be in a json format and placed under the posts/ folder (1 post/file)
(The script allows for custom folder too)




# Usage
Run the celery worker using `celery -A tasks worker --loglevel=INFO -c <Num-of-workers>`

1. **Importing a single document**:
Run the function `import_single_post` within backend/import_posts.py with the file-path to the file being imported

2. **Importing multiple documents**:
Run the function `import_multiple_posts` within backend/import_posts.py with the path to the folder containing the json documents