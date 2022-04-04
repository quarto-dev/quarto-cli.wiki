


"One button" Quarto Preview. A single gesture to automaticaly render and preview the current buffer.

Define QUARTO_RENDER_TOKEN to e.g. a UUID as a variable for the child process (quarto preview)

```
quarto preview foo.qmd --no-watch-inputs 
```

Capture this regex from the output stream: 

```
/Browse at (http:\/\/localhost\:\d+\/[^\s]*)/
```

You can now send the following http request to re-render (at any time, including with a new file)

http://localhost:7658/QUARTO_RENDER_TOKEN?path=/dir/foo.qmd

200 OK means we are re-rendering
404 or error means kill the quarto preview and restart it with the new path







