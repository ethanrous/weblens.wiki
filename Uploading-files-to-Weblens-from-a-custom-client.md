Uploading files in Weblens may seem a bit cumbersome at first, but this system allows for efficient parallel streaming of files to the server. Let’s take a look at how you could upload a file, with some example python along the way.

## Step 1: [Create an upload](https://weblens.app/docs/index.html#/Files/StartUpload)
  Call POST /upload. This starts an upload task listening for your uploads. This allows you to efficiently stream a bunch of files in parallel. This will return you an uploadId

```python
# Setup some constant values
weblens_base_url = "https://weblens.mydomain.net/api"
HOME_ID = "..."
WL_API_KEY = "..."
headers = {"Authorization": "Bearer " + WL_API_KEY}

# Generate some random bytes
RANDOM_FILE_SIZE = 1024

# Start the upload
upload_url = weblens_base_url + "/upload"
start_upload_res = requests.post(
    upload_url,
    json={"rootFolderId": HOME_ID, "chunkSize": 51200000},
    headers=headers,
)

# Check if the upload was successfully started
if start_upload_res.status_code != 201:
    print(f"Error starting upload ({start_upload_res.status_code})")
    print(start_upload_res.json())
    exit(1)

# Grab the upload id
upload_id = start_upload_res.json()["uploadId"]
```

## Step 2: [Add a file to the upload task](https://weblens.app/docs/index.html#/Files/AddFilesToUpload)
  Call `POST /upload/{uploadId}`, where `{uploadId}` is the id of the task returned by step 1. This is where you will give the file a name, location, etc. This will create an empty file and return you a `fileId`.

⚠️ IMPORTANT ⚠️ Make sure to create all your files before moving on to step 3, if you are uploading multiple files. If you create a file, and immediately fill it with bytes (in step 3), your upload task will conclude and subsequent calls to this step will return 404s

```python
# Create a new file
create_file_url = weblens_base_url + f"/upload/{upload_id}"
create_file_body = {
    "newFiles": [
        {
            "fileSize": RANDOM_FILE_SIZE,
            "isDir": False,
            "newFileName": "random_file.bin",
            "parentFolderId": HOME_ID,
        }
    ]
}
new_file_res = requests.post(
    create_file_url,
    json=create_file_body,
    headers=headers,
)

# Check if the file was successfully created
if new_file_res.status_code != 201:
    print(f"Error creating file ({new_file_res.status_code})")
    print(new_file_res.json())
    exit(1)

# Get the file id from the list of fileIds created (only 1, in this case)
file_id = new_file_res.json()["fileIds"][0]
```

## Lastly, step 3: [Upload the data](https://weblens.app/docs/index.html#/Files/UploadFileChunk)
  Call `PUT /upload/{uploadId}/file/{fileId}` replacing `{uploadId}` and `{fileId}` with their correct values given in previous steps. Make sure you add correct Content-Range headers. Body of this request is bytes. 

```python
# Get some random data for the file
file_content = random.randbytes(RANDOM_FILE_SIZE)

# Upload the chunk
upload_chunk_url = weblens_base_url + f"/upload/{upload_id}/file/{file_id}"
# Notice this request is a PUT request, not a POST
upload_chunk_res = requests.put(
    upload_chunk_url,
    data=file_content,
    headers={**headers, "Content-Range": f"0-{RANDOM_FILE_SIZE - 1}/{RANDOM_FILE_SIZE}"},
)

# Check if the chunk was successfully uploaded
if upload_chunk_res.status_code != 200:
    print(f"Error creating file ({upload_chunk_res.status_code})")
    print(upload_chunk_res.json())
    exit(1)

print("File uploaded successfully")
```