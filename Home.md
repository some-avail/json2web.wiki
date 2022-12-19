## Wiki for Json2web

If you have not done so some general information can be read on [Json2web general info](https://github.com/some-avail/json2web/blob/main/README.md)

Subjects to treat in this wiki are:
- general explanation of jester and moustachu
- explanation per module

### Jester and Moustachu

Jester is a web-server written in Nim thru which you can write server-code for a website. It exposes a DSL (domain specific language) making it easy write the server-code. (however in my opinion dsl-s can also hide relevant information and thereby obscure the inner workings, if not understood correctly). Until now I have only needed GET and POST requests, but my knowledge on webservers is little. Suffice to say that the webservers serve web-pages, either staticly or dynamicly created.

The disadvantage of web-pages is that they are allmost stateless; that is little info is maintained like in a traditional client-server-gui. Only the value of elements are fed back to the server, but the contents of elements must be regenerated in the next serving.

Helping in this comes in Moustachu. It can create place-holders in a website (moustachu-variables), in which later html-code can be substituted. Json2web (j2w) uses this pretty much. Firstly the web-page project_inner.html is substituted in project_outer.html by means of such a moustachu-variable. Secondly multiple html-elements are generated and substituted in project_inner.html by means of these moustachu-vars (in 2 or 3 curly braces). So from the webserver-perspective writing to the web-page happens thru these mous-vars, whereas reading element-values from a web-page happens thru the jester-variable request.params, in which all the control-values are stored.

The request-type GET I only use initially to get the first page-load, after which I only use POST. In POST the above-mentioned element-values are returned when the page is **SUBMITted** to the webserver. You can also feed information thru a GET to server by suffixing the info to the web-address, but I haven't used that much.

### The modules in Json2web

#### project_startup.nim
As the names says the project is compiled / started from here, so this the cause of all other happenings. 
