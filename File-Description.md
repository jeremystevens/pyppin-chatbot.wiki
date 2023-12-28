# File Description

In the Pyppin project, each file has a specific role. Here's an overview of the key files and their functionalities:

## `chatbot.py`
- **Description**: Serves as the core of the chatbot, containing the primary logic and responses.
- **Functionality**: This file processes user inputs and generates responses. It is built as a `ChatBot` class to be utilized across various interfaces.

## `server.py`
- **Description**: A Flask-based server that facilitates interaction with the chatbot via a web interface.
- **Functionality**: It imports the `ChatBot` class from `chatbot.py` to handle user inputs received through HTTP requests.

## `irc_chatbot.py`
- **Description**: Manages the integration of the chatbot with an IRC channel.
- **Functionality**: Employs the `ChatBot` class for processing and responding to IRC chatroom messages.

## `modules/`
- **Description**: Contains additional modules that extend the chatbot's capabilities.
    - **`weather.py`**: Retrieves weather information.
    - **`fetch_news.py`**: Gathers news based on specific topics.
    - **`wikipedia_search.py`**: Performs searches on Wikipedia.
    - *Other modules...*

## `keywords.py`
- **Description**: Defines a set of keywords and corresponding responses for the chatbot.
- **Functionality**: It's used by `chatbot.py` for mapping user inputs to predefined responses.

## Other Files
- **`requirements.txt`**: Lists dependencies required for the project.
- *Other files such as `LICENSE`, `README.md`, etc.*
