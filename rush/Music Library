songs = []

def show_menu():
    print("==============================")
    print("         MUSIC LIBRARY")
    print("==============================")
    print("1. Add a Song")
    print("2. View All Songs")
    print("3. Search a Song")
    print("4. Update a Song")
    print("5. Delete a Song")
    print("6. Music Statistics")
    print("7. Exit")

def is_duplicate(songs, title, artist):
    for song in songs:
        if (song["title"].lower() == title.lower()
                and song["artist"].lower() == artist.lower()):
            return True

    return False

while True:
    show_menu()
    
    choice = input("Choose an option: ")

    if choice == "7":
        print("Goodbye!")
        break

    elif choice == "1":
        title = input("Enter song title: ")
        artist = input("Enter artist: ")
    
        if is_duplicate(songs, title, artist):
            print("This song already exists!")
            continue
    
        genre = input("Enter genre: ")
        year = input("Enter release year: ")
        rating = input("Enter rating (1-5): ")

        song = {
            "title": title,
            "artist": artist,
            "genre": genre,
            "year": year,
            "rating": rating
        }

        songs.append(song)
        print("Song added successfully!")
        print(songs)

    elif choice == "2":
        if len(songs) == 0:
            print("Your music library is empty!")
        else:
           for song in songs:
            print("------------------------------")
            print("Title:", song["title"])
            print("Artist:", song["artist"])
            print("Genre:", song["genre"])
            print("Year:", song["year"])
            print("Rating:", song["rating"])

    elif choice == "3":
        search = input("Enter song title: ")
        found = False

        for song in songs:
            if search.lower() in song["title"].lower():
                print("------------------------------")
                print("Title:", song["title"])
                print("Artist:", song["artist"])
                print("Genre:", song["genre"])
                print("Year:", song["year"])
                print("Rating:", song["rating"])
                found = True

        if not found:
            print("Song not found!")

    elif choice == "4":
        search = input("Enter song title to update: ")
        found = False

        for song in songs:
            if search.lower() == song["title"].lower():
                song["title"] = input("Enter new title: ")
                song["artist"] = input("Enter new artist: ")
                song["genre"] = input("Enter new genre: ")
                song["year"] = input("Enter new year: ")
                song["rating"] = input("Enter new rating: ")


                print("Song updated successfully!")
                found = True
                break

        if not found:
            print("Song not found!")

    elif choice == "5":
        search = input("Enter song title to delete: ")
        found = False

        for song in songs:
            if search.lower() == song["title"].lower():
                songs.remove(song)
                print("Song deleted successfully!")
                found = True
                break

        if not found:
            print("Song not found!")

    elif choice == "6":
        if len(songs) == 0:
            print("Your music library is empty!")
        else:
            total_rating = 0
            highest_song = songs[0]

            for song in songs:
                total_rating += int(song["rating"])

                if int(song["rating"]) > int(highest_song["rating"]):
                    highest_song = song

            average = total_rating / len(songs)

            print("------------------------------")
            print("Total Songs:", len(songs))
            print("Average Rating:", round(average, 2))
            print("Highest Rated Song:", highest_song["title"])
            print("Rating:", highest_song["rating"])

    else:
        print("Invalid choice!")
