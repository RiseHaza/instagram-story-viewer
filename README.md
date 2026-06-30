[Instagram Story Viewer](https://apify.com/igview-owner/instagram-story-viewer?fpr=data)

# 📸 Instagram Story Viewer - View & Download Instagram Stories Anonymously

**View and download Instagram stories from any public account without logging in. Extract story images, videos, mentions, stickers, and shared media with comprehensive metadata. Perfect for social media monitoring, content analysis, and competitive research!**

## 📋 Table of Contents

- 🚀 Features
- 🎯 Use Cases
- ⚡ Quick Start
- 📊 Input Parameters
- 📤 Output Format
- 🎨 Story Elements Extracted
- ❓ FAQ

## 🚀 Features

### 📸 **Anonymous Story Viewing**

- ✅ **No Login Required** - View Instagram stories without an account
- ✅ **Anonymous Access** - Browse stories completely anonymously
- ✅ **Public Accounts** - Access stories from any public Instagram profile
- ✅ **Real-Time Data** - Get the latest active stories instantly
- ✅ **Batch Processing** - View stories from multiple users efficiently

### 🎬 **Complete Media Extraction**

- ✅ **Images & Videos** - Download both image and video stories
- ✅ **Multiple Resolutions** - Get HD, standard, and thumbnail versions
- ✅ **Direct URLs** - Access direct download links for all media
- ✅ **Audio Detection** - Identify stories with audio content
- ✅ **Metadata Included** - Full story metadata with timestamps

### 🏷️ **Advanced Story Elements**

- ✅ **User Mentions** - Extract @mentions with profile information
- ✅ **Stickers & Tags** - Capture all story stickers and their positions
- ✅ **Shared Media** - Detect shared posts and reels in stories
- ✅ **Position Data** - Get exact coordinates of all story elements
- ✅ **User Profiles** - Include complete user profile information

## 🎯 Use Cases

| Use Case | Description | Benefits |
| --- | --- | --- |
| 📊 **Social Media Monitoring** | Track competitor stories and campaigns | Monitor brand activities, analyze content strategies |
| 🎯 **Influencer Research** | Analyze influencer story content | Identify collaboration opportunities, track engagement |
| 📢 **Brand Monitoring** | Monitor brand mentions in stories | Track brand visibility, measure campaign reach |
| 📝 **Content Archiving** | Save stories before they expire | Create content archives, preserve important moments |
| 🔍 **Competitive Analysis** | Study competitor story strategies | Benchmark performance, discover trends |
| 📈 **Marketing Analytics** | Analyze story content and timing | Optimize posting schedules, improve content strategy |
| 🎓 **Research & Analysis** | Study social media behavior | Collect data for academic or market research |
| 💼 **Agency Services** | Provide story monitoring for clients | Deliver comprehensive social media reports |

## ⚡ Quick Start

### 1️⃣ **Basic Story Viewing**

```
{
  "username": "instagram"
}
```

### 2️⃣ **With User Information**

```
{
  "username": "cristiano",
  "includeUserInfo": true,
  "includeStickers": true
}
```

### 3️⃣ **Minimal Data Extraction**

```
{
  "username": "selenagomez",
  "includeUserInfo": false,
  "includeStickers": false
}
```

## 📊 Input Parameters

### Configuration Options

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `username` | String | ✅ | - | Instagram username (without @) to view stories from |
| `includeUserInfo` | Boolean | ❌ | `true` | Include user profile information in output |
| `includeStickers` | Boolean | ❌ | `true` | Extract mentions, stickers, and shared media |

### 📝 **Parameter Details**

**username**

- Must be a valid Instagram username
- Do not include the @ symbol
- Examples: `instagram`, `cristiano`, `selenagomez`
- Case-insensitive

**includeUserInfo**

- When `true`: Includes user ID, username, privacy status, and profile picture URL
- When `false`: Only basic story data is returned
- Recommended: Keep enabled for complete data

**includeStickers**

- When `true`: Extracts mentions, stickers, and shared media with position data
- When `false`: Only media URLs and basic metadata
- Useful for analyzing story engagement and collaborations

## 📤 Output Format

### 📸 **Story Data Structure**

```
{
  "source": "instagram",
  "story_id": "3773069825095106469",
  "username": "instagram",
  "user_id": "25025320",
  "taken_at": 1764004982,
  "taken_at_date": "2024-11-23T10:30:00.000Z",
  "has_audio": true,
  "original_width": 720,
  "original_height": 1280,
  "media_type": "video",
  "image_url": "https://scontent-waw2-2.cdninstagram.com/...",
  "image_url_hd": "https://scontent-waw2-2.cdninstagram.com/...",
  "image_thumbnail": "https://scontent-waw2-2.cdninstagram.com/...",
  "video_url": "https://scontent-waw2-2.cdninstagram.com/...",
  "video_width": 720,
  "video_height": 1280,
  "user_info": {
    "id": "25025320",
    "username": "instagram",
    "is_private": false,
    "profile_pic_url": "https://..."
  },
  "mentions": [
    {
      "username": "discopretty",
      "full_name": "jay ˚⋆𐘚 🛍",
      "account_id": "65337104959",
      "profile_pic_url": "https://...",
      "position": {
        "x": 0.518,
        "y": 0.885,
        "width": 0.5,
        "height": 0.059,
        "rotation": 0
      }
    }
  ],
  "shared_media": [
    {
      "media_id": "3773063662429370792",
      "media_code": "DRcnWkSCXmo",
      "media_type": "video",
      "product_type": "clips",
      "position": {
        "x": 0.5,
        "y": 0.462,
        "width": 0.5,
        "height": 0.5,
        "rotation": 0
      }
    }
  ]
}
```

### 📊 **Data Fields Explained**

| Field Category | Fields | Description |
| --- | --- | --- |
| **Basic Info** | `source`, `story_id`, `username`, `user_id` | Story identification and source |
| **Timestamps** | `taken_at`, `taken_at_date` | Unix timestamp and ISO date |
| **Media Type** | `media_type`, `has_audio` | Image or video, audio presence |
| **Dimensions** | `original_width`, `original_height` | Original media dimensions |
| **Image URLs** | `image_url`, `image_url_hd`, `image_thumbnail` | Multiple resolution options |
| **Video URLs** | `video_url`, `video_width`, `video_height` | Video download link and dimensions |
| **User Data** | `user_info` | Complete user profile information |
| **Interactions** | `mentions`, `shared_media` | Story mentions and shared content |

## 🎨 Story Elements Extracted

### 📸 **Media Content**

| Element | Description | Format |
| --- | --- | --- |
| **Images** | Story photos in multiple resolutions | JPG, PNG |
| **Videos** | Story videos with audio detection | MP4 |
| **HD Quality** | High-definition versions (640px+) | Direct URLs |
| **Thumbnails** | Low-res previews (320px) | Quick loading |

### 🏷️ **Interactive Elements**

| Element | Data Extracted | Use Case |
| --- | --- | --- |
| **Mentions** | Username, full name, profile pic, position | Track collaborations |
| **Stickers** | Type, position, rotation | Analyze engagement |
| **Shared Posts** | Media ID, type, code | Monitor content sharing |
| **Position Data** | X, Y coordinates, dimensions | Recreate story layout |

## ❓ FAQ

### **Q: Do I need an Instagram account to use this?**

**A:** No! This actor works completely anonymously without requiring any Instagram login or authentication.

### **Q: Can I view stories from private accounts?**

**A:** No, only public Instagram accounts are accessible. Private accounts will return an error or no results.

### **Q: How long are stories available?**

**A:** Instagram stories expire after 24 hours. This actor can only access currently active stories.

### **Q: What if a user has no stories?**

**A:** The actor will complete successfully but return an empty result set with a message indicating no stories were found.

### **Q: Are the download links permanent?**

**A:** No, Instagram media URLs may expire after some time. Download and save media immediately if needed.

### **Q: Can I download stories in bulk?**

**A:** Yes! You can run the actor multiple times with different usernames or integrate it into your workflow for batch processing.

### **Q: What data is included in mentions?**

**A:** Mentions include the username, full name, account ID, profile picture URL, and exact position coordinates on the story.

### **Q: Does this work for Instagram Reels?**

**A:** This actor is specifically for Instagram Stories. For Reels, you would need a different solution.

### **Q: Is this legal and compliant?**

**A:** This tool accesses publicly available data only. Users must comply with Instagram's Terms of Service and applicable laws. Use responsibly and ethically.

### **Q: How often can I run this actor?**

**A:** You can run it as often as needed, but be mindful of rate limits. The actor includes automatic retry logic and key rotation for reliability.

---

## Related Actors 🤝

- [Instagram Story Scraper](https://apify.com/igview-owner/instagram-story-viewer)
- [Instagram Highlights Scraper](https://apify.com/igview-owner/instagram-highlights-stories-viewer)
- [Instagram Post Scraper](https://apify.com/igview-owner/instagram-post-viewer)
- [Instagram Reels and Post downloader](https://apify.com/igview-owner/instagram-video-downloader)

---

## 🏷️ **Find Me Tags**

`instagram story viewer`, `instagram story downloader`, `instagram stories scraper`, `view instagram stories anonymously`, `download instagram stories`, `instagram story api`, `instagram story extractor`, `instagram story analytics`, `instagram story monitoring`, `instagram story archiver`, `instagram story saver`, `instagram story backup`, `instagram story data extraction`, `instagram story metadata`, `instagram mentions extractor`, `instagram stickers scraper`, `instagram story viewer without login`, `anonymous instagram story viewer`, `instagram story viewer online`, `instagram story downloader apify`, `instagram story scraper apify actor`, `instagram social media monitoring`, `instagram competitor analysis`, `instagram influencer research`, `instagram content analysis`, `instagram story automation`, `instagram story tracking`, `instagram story research tool`, `instagram story batch download`, `instagram story api scraper`, `instagram story viewer tool`, `instagram story data scraper`, `instagram story content extractor`

---

## 🚀 **Get Started Now**

**Ready to view Instagram stories anonymously?**

1. Click ["Try for free"](https://apify.com/?fpr=ykgg9c) to test the actor
2. Enter an Instagram username
3. Get comprehensive story data instantly

**⭐ If this actor helps your workflow, please give it a star!**

---

*Built with ❤️ by Sachin Kumar Yadav using Apify Platform*