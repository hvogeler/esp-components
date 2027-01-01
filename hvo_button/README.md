# hvo_button

A C++ wrapper around the ESP-IDF `iot_button` component, providing a convenient RAII-style interface for GPIO button handling in the `hvo` namespace.

## Dependency

Add to your project's `idf_component.yml`:

```yaml
dependencies:
  hvo/hvo_button:
    git: https://github.com/hvogeler/esp-components.git
    path: hvo_button
    version: "1.0.23"
```

## Include

```cpp
#include "button.hpp"
```

## Constructor

```cpp
hvo::Button button(
    int32_t gpio,
    int32_t active_level,
    button_event_t event_type,
    button_cb_t callback,
    void *user_data = nullptr,
    bool enable_power_save = true,
    bool disable_pull = false
);
```

| Parameter          | Type             | Default     | Description |
|--------------------|------------------|-------------|-------------|
| `gpio`             | `int32_t`        | —           | GPIO pin number the button is connected to |
| `active_level`     | `int32_t`        | —           | Logic level when button is pressed: `0` = active low, `1` = active high |
| `event_type`       | `button_event_t` | —           | Button event that triggers the callback (e.g. `BUTTON_SINGLE_CLICK`) |
| `callback`         | `button_cb_t`    | —           | Function called when the event fires |
| `user_data`        | `void *`         | `nullptr`   | Optional pointer passed to the callback. Defaults to `this` (the `Button` instance) if `nullptr` |
| `enable_power_save`| `bool`           | `true`      | Enable GPIO power-save mode |
| `disable_pull`     | `bool`           | `false`     | Disable the internal pull-up/pull-down resistor |

The `Button` object is non-copyable and non-movable. It must be kept alive for as long as button events need to be processed. The underlying `iot_button` handle is released automatically in the destructor.

## Callback signature

The callback must match the `button_cb_t` type from `iot_button`:

```cpp
void my_button_callback(void *button_handle, void *user_data);
```

- `button_handle` — the raw `button_handle_t` for the button that fired
- `user_data` — the pointer passed as `user_data` during construction (or the `Button*` itself if none was provided)

## Registering additional event callbacks

After construction you can attach callbacks for other events on the same button:

```cpp
button.register_callback(BUTTON_LONG_PRESS_START, my_long_press_cb);
```

The `user_data` pointer used during construction is reused for all subsequently registered callbacks.

## Querying the current event

```cpp
button_event_t ev = button.get_event();
button.print_event();   // logs the event name via ESP_LOG
```

## Common `button_event_t` values

| Event | Description |
|-------|-------------|
| `BUTTON_PRESS_DOWN`      | Button pressed down |
| `BUTTON_PRESS_UP`        | Button released |
| `BUTTON_SINGLE_CLICK`    | Single click detected |
| `BUTTON_DOUBLE_CLICK`    | Double click detected |
| `BUTTON_LONG_PRESS_START`| Long press started |
| `BUTTON_LONG_PRESS_HOLD` | Long press held |
| `BUTTON_LONG_PRESS_UP`   | Released after long press |

## Example

```cpp
#include "button.hpp"
#include "esp_log.h"

static const char *TAG = "main";

// Callback: receives the Button instance as user_data (default behaviour)
void on_single_click(void *button_handle, void *user_data)
{
    ESP_LOGI(TAG, "Button single click!");
}

void on_long_press(void *button_handle, void *user_data)
{
    ESP_LOGI(TAG, "Button long press!");
}

extern "C" void app_main()
{
    // Active-low button on GPIO 9, trigger on single click
    hvo::Button btn(9, 0, BUTTON_SINGLE_CLICK, on_single_click);

    // Register an additional event on the same button
    btn.register_callback(BUTTON_LONG_PRESS_START, on_long_press);

    // Keep app_main alive so the button object is not destroyed
    while (true)
    {
        vTaskDelay(pdMS_TO_TICKS(1000));
    }
}
```

### Passing custom user data

```cpp
struct AppContext {
    int counter = 0;
};

void on_click(void *button_handle, void *user_data)
{
    auto *ctx = static_cast<AppContext *>(user_data);
    ctx->counter++;
    ESP_LOGI(TAG, "Click count: %d", ctx->counter);
}

AppContext ctx;
hvo::Button btn(9, 0, BUTTON_SINGLE_CLICK, on_click, &ctx);
```
