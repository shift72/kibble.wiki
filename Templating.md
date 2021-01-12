Any builtin function from JET is also available in kibble templates. The [JET Wiki](https://github.com/CloudyKit/jet/wiki) provides some helpful examples and lists of usable functions.

# Functions

## version
Renders the version of Kibble that rendered the current template.
```html
<div>{{ version }}</div>
```

## lang
Renders the current language name
```html
<div>{{ lang }}</div>
```

## routeToSlug
Renders the url path for a given item (film, bundle, episode, etc) slug.
```html
<a href="{{routeToSlug("/film/1")}}">Link to a film</a>
<!-- more useful example -->
<a href="{{routeToSlug(film.Slug)}}">{{film.Title}}</a>
```

## routeTo
Renders the url path to a specific item (film, bundle, episode, etc) page. Will print an error if the path could not be found.
```html
<a href="{{routeTo(film)}}">{{film.Title}}</a>
```

## config
Prints the string value for a given config key. 

A default value must be provided which will be returned if the key does not exist.
```html
<div>{{config("site_name", "Example Site")}}</div>
```

## configInt
Prints the number value for a given config key. 

A default value must be provided which will be returned if the key does not exist.
```html
<div>{{configInt("slider_item_genre_max", 3)}}</div>
```

## isEnabled
Prints whether the specific feature toggle value is enabled or not.

Returns false if the feature toggle key doesn't exist.
```html
{{if isEnabled("slider_item_genres")}}
  <div>{{film.Genres.String()}}</div>
{{end}}
```