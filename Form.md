Labelled fields with client-side validation, error slots and submit/cancel
buttons.

```python
from wapyt import FieldConfig, Form, FormConfig, SelectOption

form = Form(FormConfig(
    fields=[
        FieldConfig(id="host", label="Host", required=True),
        FieldConfig(id="port", label="Port", type="number", value=22, min=1, max=65535),
        FieldConfig(id="auth", label="Auth", type="select",
                    options=[SelectOption("key", "SSH key"), SelectOption("password", "Password")]),
        FieldConfig(id="password", label="Password", type="password"),
        FieldConfig(id="confirm", label="Confirm", type="password", matches="password"),
    ],
    submit_text="Save", cancel_text="Cancel", columns=2,
), container=modal.body)
form.on_submit(lambda values: spawn(save(values), "save"))
```

## Fields

`type`: `text`, `password`, `email`, `number`, `url`, `textarea`, `select`,
`checkbox`, `hidden`.

| `FieldConfig` | |
|---|---|
| `value`, `placeholder`, `help` | Initial value, hint, help line |
| `required`, `min_length`, `pattern`, `matches` | Validation (`pattern` is a JS regex; `matches` names another field) |
| `*_message` | Override the validation copy |
| `options` | `select` choices: strings or `SelectOption(value, label)` |
| `rows` | `textarea` height |
| `min`, `max`, `step` | `number` bounds |
| `span` | Columns to span when `FormConfig(columns > 1)` |
| `disabled`, `readonly`, `autocomplete` | Control state |

`FormConfig(submit_text=None)` or `cancel_text=None` hides that button.

## Validation is a convenience

`on_submit` fires only after client-side validation passes, but **the BFF must
revalidate everything**. Show its errors with `set_error(field_id, message)`
(`None` for form-wide) or `set_errors({...})`, and disable the buttons with
`set_busy(True)` while the call is in flight.

## Events

| Method | Payload |
|---|---|
| `on_submit` | values dict |
| `on_cancel` | `{}` |
| `on_change` | `{id, value}` per edit |
| `on_invalid` | `{errors}` |

## Methods

`get_values`, `set_values`, `set_field_options`, `show_field`, `hide_field`,
`set_field_disabled`, `set_busy`, `focus_first`, `submit`, `validate`,
`set_error`, `set_errors`, `clear_errors`.

## Not yet

No date, time, radio, toggle, slider, combo or color fields; see the
[Roadmap](Roadmap).
