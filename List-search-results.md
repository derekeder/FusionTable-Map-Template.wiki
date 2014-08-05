The following describes how to show a list of results next to your map. Quite a few people have asked for this, so I figured I'd show a simple way to do it. 

Please note, though, that there are some display issues and limits with this. You won't be able to show more than 500 results at a time, and you will want to style your list to either have scroll bars, or replace your map entirely.

For a more advanced example, see the [Connect Chicago Locator](http://locations.weconnectchicago.org). [Source code](https://github.com/smartchicago/connect-chicago-locator).

#### Edit index.html

Add this to your left sidebar area.
<pre>
&lt;div class='well'&gt;
  &lt;div id='results_list'&gt;&lt;/div&gt;
&lt;/div&gt;
</pre>

#### Edit js/maps_lib.js

Add this line to the end of the __submitSearch__ function.
<pre>
MapsLib.getList(whereClause);
</pre>

Add these functions below the __displaySearchCount__ function. Note that you will need to explicitly set __selectColumns__ to the columns you want to display in your list. If you want to display more or less than 4 (the number in this example), you will need to add or remove rows in the template in the __displayList__ function.
<pre>
getList: function(whereClause) {
  var selectColumns = &quot;name, address, hours, recyclables &quot;;
  MapsLib.query(selectColumns, whereClause, &quot;&quot;, &quot;&quot;, &quot;MapsLib.displayList&quot;);
},

displayList: function(json) {
  MapsLib.handleError(json);
  var data = json[&quot;rows&quot;];
  var template = &quot;&quot;;

  var results = $(&quot;#results_list&quot;);
  results.hide().empty(); //hide the existing list and empty it out first

  if (data == null) {
    //clear results list
    results.append(&quot;&lt;li&gt;&lt;span class='lead'&gt;No results found&lt;/span&gt;&lt;/li&gt;&quot;);
  }
  else {
    for (var row in data) {
      template = &quot;\
        &lt;div class='row-fluid item-list'&gt;\
          &lt;div class='span12'&gt;\
            &lt;strong&gt;&quot; + data[row][0] + &quot;&lt;/strong&gt;\
            &lt;br /&gt;\
            &quot; + data[row][1] + &quot;\
            &lt;br /&gt;\
            &quot; + data[row][2] + &quot;\
            &lt;br /&gt;\
            &quot; + data[row][3] + &quot;\
          &lt;/div&gt;\
        &lt;/div&gt;&quot;;
      results.append(template);
    }
  }
  results.fadeIn();
},
</pre>

#### Data row hyperlinks open in a new tab

If your data row contains a hyperlink and you require the link to open in a new tab append this additional code.

<pre>
&lt;a href=\&quot;&quot; + data[row][1] + &quot;\&quot; + onclick='return !window.open(this.href);' &lt;/a&gt;
</pre>

If you do not want the link to open in a new tab and require it to open in the same window please omit

<pre>
 + onclick='return !window.open(this.href);'
</pre>