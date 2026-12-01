cmake_minimum_required(VERSION 3.22)
project(PsyBass VERSION 1.1.0)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)
FetchContent_Declare(
    JUCE
    GIT_REPOSITORY https://github.com/juce-framework/JUCE.git
    GIT_TAG 8.0.4
)
FetchContent_MakeAvailable(JUCE)

if(APPLE)
    set(PSY_FORMATS VST3 AU Standalone)
else()
    set(PSY_FORMATS VST3 Standalone)
endif()

juce_add_plugin(PsyBass
    COMPANY_NAME "SHAMAN APE"
    IS_SYNTH TRUE
    NEEDS_MIDI_INPUT TRUE
    NEEDS_MIDI_OUTPUT FALSE
    IS_MIDI_EFFECT FALSE
    COPY_PLUGIN_AFTER_BUILD FALSE
    PLUGIN_MANUFACTURER_CODE ShAp
    PLUGIN_CODE PsBs
    FORMATS ${PSY_FORMATS}
    VST3_CATEGORIES Instrument Synth
    AU_MAIN_TYPE kAudioUnitType_MusicDevice
    PRODUCT_NAME "PsyBass"
)

juce_add_binary_data(PsyBassAssets SOURCES
    Resources/emblem.png
    Resources/logo.png
)

target_sources(PsyBass PRIVATE
    Source/PluginProcessor.cpp
    Source/PluginEditor.cpp
)

target_compile_definitions(PsyBass PUBLIC
    JUCE_WEB_BROWSER=0
    JUCE_USE_CURL=0
    JUCE_VST3_CAN_REPLACE_VST2=0
)

target_link_libraries(PsyBass PRIVATE
    PsyBassAssets
    juce::juce_audio_utils
    PUBLIC
    juce::juce_recommended_config_flags
    juce::juce_recommended_lto_flags
    juce::juce_recommended_warning_flags
)
