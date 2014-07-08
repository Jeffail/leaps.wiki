#Leaps Clients

Ultimately, the requirements and implementation of leaps in your product will potentially vary greatly with other projects. Leaps aims to be extremely simple for the most basic use case, and incrementally more complex to suit your needs. This page outlines the client side of leaps, starting from the most basic example and gradually adding complexity around areas such as authentication, session and user handling.

The main leaps client is currently written in plain JavaScript, designed to work within a web browser. If you download a leaps package (.tar.gz) from the releases page then you can find the client scripts in the 'js' directory. Each file is a different combination of leaps client components to use based on your requirements, if you're not sure which one to use then choose either leaps-all.js or leaps-all-min.js.

Once you've picked your client script place it in your web directory and include the script in your webpage. To activate leaps you must first connect to the leaps service, and then you must join or create a document. Here is a basic example:

```JavaScript
var client = new leap_client();

client.on("connect", function() {
	client.join_document("test_document");
});

client.connect("ws://" + window.location.host + "/socket");
```

The URL to use for connecting to a leaps service will depend on your service configuration. Once a document is joined by the leaps client it will begin synchronizing with the server, and therefore any other users connected to the same document. This of course means nothing if you aren't presenting the document in the web page somehow.

##Editors

Leaps itself isn't a text editor solution, it is a service that runs in the background to keep an existing editor solution synchronized with other users. Therefore, to present a leaps document in your web page you need to choose an editor out of these options:

- [Ace Editor](http://ace.c9.io/)
- [CodeMirror](http://codemirror.net/)
- A plain old textarea HTML element

Regardless of which editor you choose, the act of binding leaps to that document is almost the exact same. It looks like this:

```JavaScript
var ace_editor = ace.edit("editor");

var leaps_client = new leap_client();
leaps_client.bind_ace_editor(ace_editor);
```

```JavaScript
var codemirror_editor = CodeMirror.fromTextArea(document.getElementById("editor"));

var leaps_client = new leap_client();
leaps_client.bind_codemirror(codemirror_editor);
```

```JavaScript
var leaps_client = new leap_client();
leaps_client.bind_textarea(document.getElementById("leaps-textarea"));
```

