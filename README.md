# YouTubeSearch

An Android app that searches YouTube and shows the results in a list.
Assignment 2 for the course Mobile App Development 2 (ITNM3317).

## Features

- Search for videos by typing a term and tapping **Search**.
- Shows up to 25 videos, each with its thumbnail, title, channel, publish time and description.
- Shows a loading indicator while the data is being fetched.
- Shows a clear message when:
  - the search box is empty
  - there is no network connection
  - there are no results
  - YouTube refuses the request, for example because of a wrong API key

## Built with

- Java
- YouTube Data API v3
- `HttpURLConnection` for the network request
- `AsyncTask` to run the request off the main thread
- `RecyclerView` for the list
- Glide to load the thumbnails

## Setup

1. Clone or download this repository.
2. Open the project folder in Android Studio.
3. Wait for the Gradle sync to finish. The first sync needs an internet connection.
4. Run the app on an emulator or a device with Android 7.0 (API 24) or newer.

The API key is the `API_KEY` constant in `NetworkUtils.java`. To use another key, change its value.

## Project structure

The Java files are in `app/src/main/java/com/example/youtubesearch`.

| File | Purpose |
|---|---|
| `MainActivity.java` | Reads the search term, checks the network and starts the search |
| `FetchVideos.java` | `AsyncTask` that gets the response, reads the JSON and updates the screen |
| `NetworkUtils.java` | Builds the request URL and connects to the YouTube API |
| `Video.java` | Model class that holds the data of one video |
| `VideoAdapter.java` | Shows the videos in the `RecyclerView` |
