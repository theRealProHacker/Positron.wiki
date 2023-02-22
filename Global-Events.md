Global/Window Events only fire on the `<html>` element/the document. So call them by doing `J("html").on(event, callback)`.  
- `online` and `offline` with no attributes
- `resize`: 
    - `size = (width, height)`

- All other pygame events (except for `WINDOWRESIZED`) lowercased.  
  The arguments of the event are copied from pygame, so look into the [documentation](https://www.pygame.org/docs/ref/event.html), 
  where you will find a list of window events with their attributes. 