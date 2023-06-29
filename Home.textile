h1. jQuery Arrows

h2. Demos

h2. Usage

```html
<!-- Include jQuery and the Arrows plugin -->
<script src="https://code.jquery.com/jquery-latest.min.js"></script>
<script src="jquery.connections.js"></script>
<!-- Connect your elements like in this example -->
<script>
  jQuery(document).ready(function() {
    jQuery('#parent').arrows({ to: '.child' });
  });
</script>
```
See [[the API|API]] for a complete list of methods and options.
