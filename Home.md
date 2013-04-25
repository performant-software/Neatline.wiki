This is a place for running notes on the development of the Neatline plugin for Omeka.

## Known Issues
If you rely on Google's [mod_pagespeed](https://developers.google.com/speed/pagespeed/mod), this can cause some issues with the Simile Timeline widget. Because of the way in which timeline implements loading its files, the default configuration of `mod_pagespeed` will rewrite the URL incorrectly. There's [probably a filter for this](https://developers.google.com/speed/docs/mod_pagespeed/config_filters), and if you figure out which one it is, let us know!