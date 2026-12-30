# Funny Monkey

The website for the Funny Monkey games, six TV games for young children. It's hosted on
GitHub Pages at https://funny-monkey-games.github.io/

- `index.html`: the games
- `privacy.html`: the privacy policy for the games and the website
- `404.html`: shown for any address that doesn't exist. Its links start with `/`, because
  it can be shown at any path. Links in the other pages are relative.
- `style.css`: the only stylesheet
- `img/`: for each game, a big picture (1120 px wide), a small one ending in `-2` (600 px)
  and an icon (192 px). `social.jpg` is the preview shown when somebody shares a link.
- `fonts/`: Lilita One, with its licence (SIL Open Font License)

It's written by hand, with no build step and nothing loaded from other sites. To look at it:

```
python3 -m http.server 8000
```

To swap a picture, keep its name and size, and strip its metadata:

```
magick new.png -strip -resize 1120x -quality 80 img/monster-truck.webp
```

When a game changes what it saves or fetches, update `privacy.html` and its date.
