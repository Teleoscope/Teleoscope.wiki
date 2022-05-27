# Usage
- Run the celery worker using `celery -A tasks worker --loglevel=INFO -c <Num-of-workers>`
- `cd backend`


1. **Importing a single document**:
`python3 backend/import_posts.py -f <Path-to-file>`

2. **Importing multiple documents**:
`python3 backend/import_posts.py -d <dir-path>`


*** Only json files are supported ***