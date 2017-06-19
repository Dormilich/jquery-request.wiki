## AJAX Events

- before
  * submit
- after
  * success (with response data)
  * error (with error message)
  * complete

## Data

- Setup configuration options with _data-*_
- Read AJAX params from _data-*_ and _.data()_ before submit
- Must allow setting AJAX params after initialisation (_.data()_ only reads _data-*_ on init, using _.dataset_ does not affect _.data()_ and vice versa)

## Icons

Options:
- **iconDefault** ~ (required) the original icon class (name). Needs to be explicitly set to know, which class to replace for the _pending_/_error_ states.
- **iconPending** ~ (optional) the icon class to use in the _pending_ (while AJAX has not responded) state
- **iconError** ~ (optional) the icon class to use in the _error_ (when AJAX has failed) state
- **iconClass** ~ (optional) the base class for the used icons (e.g. ui-icon => jQueryUI). Can be used for shorter definitions. (`data-icon-class="fa" data-icon-default="pencil"` would be equivalent to `data-icon-default="fa-pencil" data-icon-pending="fa-spinner" data-icon-error="fa-ban"`)
- **icons.{class}** ~ pre-defined sets for the _pending_/_error_ states, e.g. _fa_ (Font Awesome), _glyphicon_ (Bootstrap), _ui-icon_ (jQueryUI)