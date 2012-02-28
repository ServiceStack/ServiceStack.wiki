Of course, you can call your ServiceStack webservice from your JavaScript client, too. But ServiceStack doesn't provide a custom client for JavaScript, so we recommend to use external ones like jQuery. 

### Using jQuery:

```javascript
$.getJSON("http://localhost/Backbone.Todo/todos", function(todos) {
    alert(todos.length == 1);
});
```