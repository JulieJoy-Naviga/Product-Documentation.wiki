# Table of Contents
1. [How to create a Table in markdown?](#how-to-create-a-table-in-markdown)
2. [Creating a Mail Link](#Creating-a-Mail-Link)
3. [Uploading an image file in Wiki](#Uploading-an-image-file-in-Wiki)

## Creating a Table in markdown
**Syntax:**
| Col1 heading | Col2 heading | Col 3 heading |
-- | -- | -- |
| Col1 Text | Col2 Text | Col 3 Text | 

**Example of a Table in Markdown:**

|Information Type | Description |
-- | -- |
| Concept | Use it to provide conceptual information, answering the question, "What's this?" |
| Task | Use it to provide instructional information, answering the question, "How to do this?" |
| Reference | Use it to provide additional information, such as a table with reference values or additional information" |

## Creating a Mail Link
**Syntax:**
[mail text](mailto:email address)

**Example**
[juliejoys2020@gmail.com](mailto:juliejoys2020@gmail.com)

## Uploading an image file in Wiki:
1. Upload the image to your GitHub repository. For this: Navigate to the <> Code Menu. Click the + button adjacent to the '<> Code' button. Choose the option 'Upload Files' from the drop-down.
2. Get the raw URL of the image. For this: Navigate to the image in the GitHub repository. Right-click on the image file and copy the image link. 
3. On the wiki page, type in the Markdown image syntax. This will embed the image.

**Syntax:**
!{Description of the image}(image raw link)

**Example:**
![Beautiful flowers](https://github.com/JulieJoy-Naviga/Product-Documentation/blob/main/The%20flowers.jpg?raw=true)

## Inserting YouTube Video link
Inserting a YT video link is a bit tricky. An HTML snippet will do the job.
The thumbnail of the YT video can be created as follows:
1. Identify the YouTube video ID from the video URL. Tip: The code after "v=" in the YT URL is the unique video ID.
2. Construct the thumbnail URL using the appropriate format. The format could be Default, Medium Quality, High quality, Standard resolution, or Maximum resolution.
3. Embed the thumbnail image in the GitHub wiki page using Markdown. 

**Syntax for medium quality:**
![Alt text](https://img.youtube.com/vi/VIDEO_ID/mqdefault.jpg)

<div align="left">
  <a href="https://www.youtube.com/watch?v=wEpeTyazaKI">
  <img src="https://img.youtube.com/vi/wEpeTyazaKI/mqdefault.jpg">
</a>
</div>

