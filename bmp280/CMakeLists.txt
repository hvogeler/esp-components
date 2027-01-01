idf_component_register(SRCS "bmp280.cpp"
                       INCLUDE_DIRS "include"
                       REQUIRES esp_driver_i2c i2c)
