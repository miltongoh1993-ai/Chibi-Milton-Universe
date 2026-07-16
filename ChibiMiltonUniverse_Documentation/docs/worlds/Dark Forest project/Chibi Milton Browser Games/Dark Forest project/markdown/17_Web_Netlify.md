# 17. Web and Netlify Architecture

Public entry:

`https://garden.miltongoh.net`

Dark Forest destination:

`https://forest.miltongoh.net`

The Grace Garden Golden Portal redirects the browser to the Dark Forest URL. The Dark Forest completion and defeat menus can redirect back to the Grace Garden title screen.

Each world has:

- Separate Godot web export
- Separate Netlify site
- Separate save scope
- Separate player codes
- Independent rewards and achievements

There is no cross-world save transfer for Version 1.0.
