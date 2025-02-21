Uploading files in Weblens may seem cumbersome at first, but this system allows for efficient parallel streaming of files to the server. Follow these steps to upload a file using Python.

## Step 1: [Create an upload](https://weblens.app/docs/index.html#/Files/StartUpload)
Call `POST /upload` to start an upload task that will listen for your uploads. This allows you to efficiently stream multiple files in parallel. The response will include an uploadId.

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
Call POST `/upload/{uploadId}` to create files within the upload task. This step is where you can define file names, sizes, and locations. Ensure all files are created before proceeding to the next step. This request takes a list of file paramaters, so there is no need to make a request per file you wish to upload.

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
Call `PUT /upload/{uploadId}/file/{fileId}` to upload the actual file data. Ensure you include the correct Content-Range headers. Chunking is allowed here, so long as your Content-Range header is correct. Chunking is required for files larger than the chunk size specified in step 1. This step requires many requests to be made if you are uploading many files, and therefore can (and is recommended to) be done in parallel.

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