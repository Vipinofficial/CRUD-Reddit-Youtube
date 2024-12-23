# CRUD App for YouTube and Reddit

This web application allows users to perform CRUD (Create, Read, Update, Delete) operations on both YouTube and Reddit platforms. Built using **Streamlit**, it offers a simple and intuitive interface to interact with these platforms.

---

## Features

### Reddit Operations
- **Create Post**: Create text, image, or video posts in a specified subreddit.
- **Read Post**: Retrieve details of a specific post by its ID.
- **Update Post**: Modify the title and content of an existing post.
- **Delete Post**: Remove a post using its ID.

### YouTube Operations
- **Upload Video**: Upload videos with title, description, and privacy settings.
- **Read Video**: Retrieve details of a specific video by ID.
- **Update Video**: Edit the title and description of existing videos.
- **Delete Video**: Delete a video from your channel.
- **List Videos**: Display a list of recent videos from your channel.

---

## Setup Instructions

To run the app locally, follow these steps:

### Prerequisites
1. **Python 3.8 or higher** installed.
2. Required Python libraries:
   - `streamlit`
   - `praw` (for Reddit)
   - `google-api-python-client` (for YouTube)
   - `python-dotenv`
3. **API credentials** for Reddit and YouTube.

### Step 1: Clone the Repository
```bash
git clone <repository_url>
cd <repository_folder>
License
This project is licensed under the MIT License.
