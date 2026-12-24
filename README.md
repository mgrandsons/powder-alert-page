# Powder Alert page

`page.html` is the template of the Powder Alert web page (Pyrenees snow alerts). The n8n workflow reads it from this repository,
puts the day's data in place of `__DATA__` and serves it at https://starlink.supersonik.ai/webhook/powder-alert.
A change pushed here shows on the page within about 10 minutes.

The 3D map and the snow depth layer use open data from La neu en xifres (laneuenxifres.cat, CC BY 4.0); the snow depth
layer is our own code of the method it publishes. See the "Sources and licences" section of the page.
