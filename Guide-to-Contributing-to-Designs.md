## Work Board

The Design Project is where all proposed designs are stored to be progressively integrated into the Hackerspace.

## Layout

Layouts are are written in HTML and information populated with Ruby in erb brackets `<%= some_ruby %>`.

These are stored in `app/views`

### Partials

Views can be broken up with partials, these are identified with an underscopre '_' before the filename.

## Styles

Style sheets are written SCSS (see [SASS](https://sass-lang.com/)) and rendered as CSS.

## Interactivity

There is currently very little JavaScript at the moment, but what ever is there is in `app/assets/javascripts`