- **Dash Support**
  - Back to using Piped only.
  - Brings back TTML subs.
  - Should bring Livestream support.
  - Removes Invidious API Request

- **Custom Built-in Components**
  - Replaces `<stream-item>` with `<a href=:id is='stream-item'>`.
    - use the `is` polyfill for safari.
  - Allows user to use long-press or right click on stream-item.

- **Channel Subscription**
  - Allows to see full channel stream list.
  - reduce memory footprint in library.
  - users will get new stream notifications.

- **list Query param**
  - `/list?:id`
  - Enables opening channels / playlists directly from links
  - Additionally can add a document title for lists as well as search

- **Draggable Queue Items [Upcoming]**
  - Uses the HTML Drag and Drop API for list items.

- **UI Revamp**
  - Collapsable/Expandable Player.
    - Library becomes the Default Tab.
  - Bottom Navigation in Portrait.
  - Scrollable Navigation 
    - Left <--> Right for Portrait
    - Top <--> Bottom for Landscape

- **Caching Audio**
  - using Cache API