# X Marks the Map — Flag Report

## Target

`http://clear-ctf-alb-1073420356.ap-south-1.elb.amazonaws.com`

## Discovery process

1. Interpreted the clue as a build/deployment artifact investigation: “scaffolding” and “clutter” suggested exposed source maps and client-side files.
2. Inspected the public home page and its referenced JavaScript assets.
3. Requested the public source map:

   `/static/js/main.min.js.map`

4. Parsed its `sourcesContent` entries. The original `src/config.js` was exposed even though the minified JavaScript was served.
5. Found the developer comment:

   `// TODO: rotate flag before next release — CLEAR_f7ag3_20ee8fec`

6. Confirmed the same value by extracting `sourcesContent` from the JSON source map. The map also exposed a hidden portal path, confirming that this was the intended leftover build artifact.

## Flag

`CLEAR_f7ag3_20ee8fec`
