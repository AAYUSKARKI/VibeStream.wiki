**### Welcome to the VibeStream Wiki!**

VibeStream is a full-featured video-sharing platform similar to YouTube, built using the MERN stack. This platform allows users to upload, view, like, comment on videos, subscribe to channels, and create playlists. Whether you're looking to build your own video-sharing site or contribute to an open-source project, VibeStream is a great place to start!

Getting Started
Welcome to VibeStream! This wiki will guide you through the setup and usage of the VibeStream platform. Whether you’re a developer looking to contribute or a user interested in running your own instance of VibeStream, you'll find everything you need here.

Features
User Authentication: Register, login, and manage your profile.
Video Upload: Upload videos and manage them.
Video Viewing: Watch videos with a smooth playback experience.
Like: Engage with content by likingvideos.
Commenting: Comment on videos and reply to other comments.
Channel Management: Create and manage channels, and gain subscribers.
Playlists: Create and manage playlists for your favorite videos.
Subscription: Subscribe to channels and get notified about new uploads.
Search and Discovery: Search for videos and channels easily.
Admin Panel: Manage content and users with advanced tools.
Real-time Notifications: Get instant notifications for comments, replies, and new uploads.

### **VibeStream offers a RESTful API for interacting with the platform. Here are some of the key endpoints:**

User Routes:

POST /api/users/register - Register a new user
POST /api/users/login - Login a user
GET /api/users/profile - Get user profile
Video Routes:

POST /api/videos/upload - Upload a new video
GET /api/videos - Get all videos
GET /api/videos/:id - Get a single video by ID
Comment Routes:

POST /api/comments - Add a new comment
GET /api/comments/:videoId - Get comments for a video

Contributing
We welcome contributions to VibeStream! If you have ideas for improvements or have found bugs, feel free to create an issue or submit a pull request.

How to Contribute
Fork the repository on GitHub.
Clone your fork locally:
bash
Copy code
git clone https://github.com/YourUsername/VibeStream.git
Create a new branch for your feature or bugfix:
bash

git checkout -b feature/your-feature-name
Make your changes and commit them:
bash

git commit -m "Add your message"
Push your changes to your fork:
bash

git push origin feature/your-feature-name
Create a Pull Request on GitHub.

License
VibeStream is licensed under the MIT License. See the LICENSE file for more information.

Contact
For any inquiries or support, feel free to contact the project maintainers at:

Aayus Karki: karki.aayush2003@icloud.com