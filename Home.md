## Wiki for Json2web

If you have not done so some general information can be read on [Json2web general info](https://github.com/some-avail/json2web/blob/main/README.md)

Subjects to treat in this wiki are:
- general explanation of jester and moustachu
- explanation per module

### Jester and Moustachu

Jester is a web-server written in Nim thru which you can write server-code for a website. It exposes a DSL (domain specific language) making it easy write the server-code. (however in my opinion dsl-s can also hide relevant information and thereby obscure the inner workings, if not understood correctly). Until now I have only needed GET and POST requests, but my knowledge on webservers is little. Suffice to say that the webservers serve web-pages, either staticly or dynamicly created.

The disadvantage of web-pages is that they are allmost stateless; that is little info is maintained like in a traditional client-server-gui. Only the value of elements are fed back to the server, but the contents of elements must be regenerated in the next serving.

Helping in this come in Moustachu. It can create place-holders in a website (moustachu-variables), in which later html-code can be substituted. Json2web (j2w) uses this pretty much. Firstly the web-page project_inner.html is substituted in project_outer.html by means of such a moustachu-variable.
