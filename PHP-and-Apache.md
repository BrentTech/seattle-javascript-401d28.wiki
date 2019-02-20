Scripting languages. Traditionally done in one file. It takes in the file, converts it, compiles it, runs it, and outputs.

Node Server: Server->PORT, Handle specific requests in a specific way (get, post, ...), static rendering. 1 Domain per server. Node can run about 500/s requests.

Apache Server: Unlimited websites per server, static only, dynamic apps go through shell out -> spit out process. The dynamic apps section is restricted to about 20/s when finely tunes and working extremely efficiently.

etc/apache2 is where files are stored. Pronounced etsy.