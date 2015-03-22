
# Step Definitions
## Web
Step definitions should include the name of the user who is doing them, eg.: `When "Thomas" writes a blog post`

This makes each individual step self-contained, allowing multiple actors to exist within one story. It also explicitly states who the user is, lest there ever be confusion. Further, your actual step definitions often benefit from knowing who the current user is, and this frees them from needing to rely on implicit declarations in previous steps. 

All in all, it's just more explicit and modular. 