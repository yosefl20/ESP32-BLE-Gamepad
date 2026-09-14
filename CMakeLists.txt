set(SDK_SOURCES
       BleConnectionStatus.cpp
       BleGamepad.cpp
       BleOutputReceiver.cpp
       BleXInput.cpp
       BleFeatureReport.cpp
       BleGamepadConfiguration.cpp
       BleSInput.cpp
)

idf_component_register(SRCS ${SDK_SOURCES}
                       INCLUDE_DIRS
                            "."
                       PRIV_REQUIRES
                            arduino-esp32
                            NimBLE-Arduino
                       REQUIRES
                       )
