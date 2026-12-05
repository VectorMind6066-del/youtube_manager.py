# YouTube Manager

A beginner-friendly Python command-line application for managing a collection of YouTube video names and durations.

> Video information is stored only while the program is running.

## Features

- Add a video name and duration
- Rename an existing video
- Delete a video by its list index
- Display all saved videos
- Exit through an interactive menu

## Requirements

- Python 3.10 or newer
- A terminal or command prompt

The project uses only Python's standard library, so no additional packages are required.

## Installation

Clone the repository:

```bash
git clone https://github.com/VectorMind6066-del/youtube_manager.py.git
cd youtube_manager.py
```

## Usage

Run the program:

```bash
python youtube_manager.py
```

You will see a menu with the following options:

```text
1. Add a video
2. Rename a video
3. Delete a video
4. List all videos
5. Exit
```

Enter the number corresponding to the action you want to perform.

### Example

```text
Enter what you want to do: 1
Enter the name of video: Python Basics
Enter the length of video(Duration): 12:30
Your video is successfully added!!!
```

## Project Structure

```text
youtube_manager.py  # Main application and menu logic
README.md           # Project documentation
```

## Important Notes

- Videos are stored in a Python list and are cleared when the program closes.
- Rename and delete actions require a valid video index.
- The application currently supports only in-memory storage; it does not save videos to a file or database.

## Author

Created by [VectorMind6066-del](https://github.com/VectorMind6066-del).

## License

No license has been specified for this project.
