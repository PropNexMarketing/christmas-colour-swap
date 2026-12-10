# Christmas Gift Swap

A one-page gift swap for a department Christmas party. Nobody needs to sign in.

- **Everyone:** open the same link and go through three steps: type your name, write a wish list (or choose "surprise me"), then spin the wheel once the host starts the draw to see who you're giving to and what they want.
- **Host:** open the admin link to enter who's coming, see who has filled in, start the draw, and see all pairs.

The page only shows. The names, wish lists and draw are stored by a small Google Apps Script web app that belongs to the host, set in `API` near the top of the script. Everyone sees only counts until they type their own name; the full list and the pairs are only returned with the admin key, which lives in the Apps Script and is not in this repository.
