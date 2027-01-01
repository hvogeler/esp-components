idf_component_register(
    SRCS "weact_epaper_2in13.c"
    INCLUDE_DIRS "include"
    REQUIRES esp_driver_spi esp_driver_gpio
)
