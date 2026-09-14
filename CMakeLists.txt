set(SDK_SOURCES
       "./BleConnectionStatus.cpp"
       "./BleFeatureReport.cpp"
       "./BleGamepad.cpp"
       "./BleGamepadConfiguration.cpp"
       "./BleNUS.cpp"
       "./BleOutputReceiver.cpp"
       "./BleSInput.cpp"
)

idf_component_register(SRCS ${SDK_SOURCES}
                       INCLUDE_DIRS
                            "."
                       PRIV_REQUIRES
                            arduino-esp32
                            NimBLE-Arduino
                       REQUIRES
                       )
