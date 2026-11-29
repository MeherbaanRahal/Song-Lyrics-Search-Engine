# Song Lyrics Search Engine

## Project Overview

This project is a search engine developed using C++ that allows users to find songs based on keywords in their lyrics. Users can search for specific words, combinations of words, or exclude certain words from their search results.

The goal of this project was to understand how search engines work and how data structures can be used to organize and retrieve information efficiently.

## Technologies Used

- C++
- Maps and Sets
- Inverted Indexing
- File Processing
- String Manipulation
- GoogleTest
- Visual Studio Code

## Development Process

The project was divided into four main stages:

1. **Text Processing:** Cleaning words by converting them to lowercase and removing unnecessary punctuation.

2. **Data Indexing:** Creating an inverted index that connects individual words to the songs containing them.

3. **Search Functionality:** Implementing search queries using set union, intersection, and difference.

4. **User Interface:** Creating a terminal-based interface where users can enter search queries and view matching songs and artists.

## Challenges and Solutions

One challenge in this project was handling words with punctuation, uppercase letters, and repeated occurrences. Cleaning the words before storing them helped maintain consistency throughout the search engine.

Another challenge was handling searches containing multiple keywords. Using set operations allowed the program to combine, filter, and exclude results based on the user's query.

## Results and Reflection

The application allows users to search for songs using keywords and displays matching song titles and artists.

Through this project, I gained a better understanding of maps, sets, text processing, and how search engines retrieve information. I also developed my skills in software testing and debugging.

In the future, I would like to improve the application by adding a graphical interface, search suggestions, and results ranked by their relevance.

## Project Screenshot

![Song Lyrics Search Engine](Demoscreenshot.jpeg)

The search engine displaying matching songs based on a user's search query.

