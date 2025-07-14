## Kibble

Kibble is a static site builder for the [SHIFT72 platform](https://www.shift72.com/).

You'll probably want to use it in conjunction with a premade template, for example:

 - [shift72/shift72-template](https://github.com/shift72/shift72-template): our standard site template that you can fork
 - [shift72/core-template](https://github.com/shift72/core-template): the library providing the base template functionality used by shift72-template

You can use Kibble to run your a site template locally for development, then publish a new version of the template to your SHIFT72 site. Whenever your site content changes, our servers will rebuild your site using your latest published template.

## Installation

Prebuilt binaries are available via npm. This will be a dependency in your template's package.json

```sh
$ npm i s72-kibble
```

## Usage
All templates are rendered using [CloudyKit Jet v2](https://github.com/CloudyKit/jet/).

Any builtin function from Jet is also available in kibble templates. The [Jet Wiki](https://github.com/CloudyKit/jet/wiki) provides some helpful examples and lists of usable functions.

 - [kibble.json reference](kibble.json-Reference)
 - [Jet Template Syntax](https://github.com/CloudyKit/jet/wiki/3.-Jet-template-syntax)
 - [Kibble provided globals](Templating)
 - [shift72-template wiki](https://github.com/shift72/shift72-template/wiki): docs around using our template
