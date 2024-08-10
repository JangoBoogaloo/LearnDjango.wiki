## Variables
`{{ variable_name }}`

## Tags
`{% for item in menu %}`

### if
```Django
{% if logged_in %}
...
{% else %}
...
{% endif %}
```
`{% for item in menu %}`


### for loop

```Django
<ul>
{% for item in menu %}
  <li> {{ item.name}} {item.price}}</li>
{% endfor %}
</ul>
```

## Filter
```Django
{{string|upper}}
```

```Django
{{today_date|date:"Y-m-d"}}
```

## Comments
```Django
{% comment "comment name" %}
... your comment ...
{% endcomment %}
```
