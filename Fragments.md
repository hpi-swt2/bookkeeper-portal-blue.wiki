## Itemcard

We created an item card fragment to unify the UI of search results and dashboard. To use the card, you can use something like the following (`@results` is the list containing the items):

```erb
<div class="row row-cols-1 row-cols-md-4 g-3">
    <% @results.each do |result| %>
        <%= render :partial => "partials/itemcard", :locals => { :item => result } %>
    <% end %>
</div>
```

If you need to change the styling, you can find the relevant classes [here](https://github.com/hpi-swt2/bookkeeper-portal-blue/blob/dev/app/assets/stylesheets/itemcard.scss). Be aware that these classes change the styling on every page using this fragment.