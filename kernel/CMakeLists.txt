cmake_minimum_required(VERSION 3.20)

# NASM
set(CMAKE_ASM_NASM_OBJECT_FORMAT elf32)
enable_language(ASM_NASM)

# Project configuration

set(MERDENOS_ROOT "${CMAKE_CURRENT_LIST_DIR}/..")
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)


# Build options

set(MERDENOS_OPT_LEVEL "0" CACHE STRING
    "Kernel optimization level (0, 1, 2, 3)")

set_property(CACHE MERDENOS_OPT_LEVEL PROPERTY STRINGS 0 1 2 3)

if(NOT MERDENOS_OPT_LEVEL MATCHES "^[0-3]$")
    message(FATAL_ERROR "Invalid MERDENOS_OPT_LEVEL")
endif()

# Kernel C/C++ sources


set(KERNEL_SOURCES

    # Core
    kernel/kernel.c
    kernel/system.c

    # Boot
    kernel/boot/debug_power.c

    # GDT / IDT / PIC
    kernel/GDT/GDT.c
    kernel/IDT/IDT.c
    kernel/PIC/PIC.c

    # Errors
    kernel/errors/kernel-panic.c

    # Drivers
    kernel/drivers/vga.c
    kernel/drivers/vga_s.c
    kernel/drivers/keyboard.c
    kernel/drivers/frambuffer.c
    kernel/drivers/hardware.c
    kernel/drivers/ACPI.c
    kernel/drivers/IDE_drive.c
    kernel/drivers/rtc.c
    kernel/drivers/bmp.c
    kernel/drivers/png.c
    kernel/drivers/pndraw.c
    kernel/drivers/klog.c

    # GPU
    kernel/drivers/gpu/BGA.c
    kernel/drivers/gpu/intel_gpu.c

    # Mouse / USB
    kernel/drivers/mouse/Hid_Mouse.c
    kernel/drivers/mouse/PCI.c
    kernel/drivers/mouse/UHCI.c
    kernel/drivers/mouse/USB.c
    kernel/drivers/mouse/cursor_clean.c
    kernel/drivers/mouse/i2c_dw.c
    kernel/drivers/mouse/i2c_hid.c
    kernel/drivers/mouse/mouse.c
    kernel/drivers/mouse/mouse_cmd.c
    kernel/drivers/mouse/pci_dump.c
    kernel/drivers/mouse/ps2.c
    kernel/drivers/mouse/touchpad.c
    kernel/drivers/mouse/usb_dbg.c
    kernel/drivers/mouse/usb_libc.c
    kernel/drivers/mouse/usb_mem.c
    kernel/drivers/mouse/usb_msc.c
    kernel/drivers/mouse/usb_net.c
    kernel/drivers/mouse/xhci.c
    kernel/drivers/mouse/xhci_hid.c

    # Networking
    kernel/drivers/net/E1000.c
    kernel/drivers/net/NET.c
    kernel/drivers/net/NET_cmd.c
    kernel/drivers/net/Net_crypto.c
    kernel/drivers/net/iwl.c
    kernel/drivers/net/net_http.c
    kernel/drivers/net/net_tcp.c
    kernel/drivers/net/net_tls.c
    kernel/drivers/net/net_udp.c
    kernel/drivers/net/netdev.c
    kernel/drivers/net/wifi.c
    kernel/drivers/net/wifi_crypto.c

    # Networking C++
    kernel/drivers/net/ethernet.cpp

    # Audio
    kernel/drivers/pc_speaker.cpp
    kernel/drivers/speaker_api.cpp

    # Filesystems
    kernel/filesystems/EXFAT.c
    kernel/filesystems/fat32.c
    kernel/filesystems/fat32_mkfs.c
    kernel/filesystems/ram_files.c

    # Memory
    kernel/memory/PMM.c
    kernel/memory/memory.c
    kernel/memory/bootmod.c

    # Scheduler
    kernel/schluder/schluder.c

    # Fonts
    kernel/fonts/font.c
    kernel/fonts/fonts_gen.c

    # Images
    kernel/images/image.c
    kernel/images/wallpaper.c

    # Usermode
    kernel/usermode/usermode.c
    kernel/usermode/upaging.c
    kernel/usermode/uproc.c
    kernel/usermode/uembed.c

    # Standard library
    stdlib/stdio.c

    # MerdenLanguage
    langs/MerdenLanguage/merden.c
    langs/Python/mpy.c

    # Shell
    system/shell/shell.c
    system/shell/usbfs.c
    system/shell/graphic/console.c
    system/shell/IDE_cmd.c

    # GUI
    system/GUI/gui.c
    system/GUI/gui_demo.c
    system/GUI/browser/browser.c
    system/GUI/browser/browser_pages.c
    system/GUI/browser/web_core.c
    system/GUI/browser/web_css.c
    system/GUI/browser/web_layout.c
    system/GUI/browser/web_js.c
    system/GUI/browser/web_svg.c
    system/GUI/calc.c
    system/GUI/editor.c
    system/GUI/explorer.c
    system/GUI/imgview.c
    system/GUI/pain.c
    system/GUI/settings.c
    system/GUI/syntax_c.c
    system/GUI/terminal.c
    system/GUI/theme.c

    # Setup
    system/setup/merden_cfg.c
    system/setup/setup.c
    system/setup/installer.c

    # Top panel
    system/top_panel/top_panel.c
)

# Assembly sources
set(KERNEL_ASM_SOURCES

    kernel/boot/boot.asm

    kernel/GDT/GDT.asm
    kernel/GDT/GDT_realmode.asm

    kernel/IDT/IDT.asm

    kernel/schluder/switch.asm
)

# Resolve source paths


list(TRANSFORM KERNEL_SOURCES
    PREPEND "${MERDENOS_ROOT}/")

list(TRANSFORM KERNEL_ASM_SOURCES
    PREPEND "${MERDENOS_ROOT}/")

foreach(SOURCE IN LISTS KERNEL_SOURCES KERNEL_ASM_SOURCES)
    if(NOT EXISTS "${SOURCE}")
        message(FATAL_ERROR
            "Kernel source does not exist: ${SOURCE}")
    endif()
endforeach()

# Kernel executable

add_executable(merden_kernel
    ${KERNEL_SOURCES}
    ${KERNEL_ASM_SOURCES}
)

# Include directories


target_include_directories(merden_kernel PRIVATE

    "${MERDENOS_ROOT}"

    "${MERDENOS_ROOT}/kernel"
    "${MERDENOS_ROOT}/kernel/headers"
    "${MERDENOS_ROOT}/kernel/drivers"
    "${MERDENOS_ROOT}/kernel/drivers/net"
    "${MERDENOS_ROOT}/kernel/drivers/mouse"

    "${MERDENOS_ROOT}/stdlib"

    "${MERDENOS_ROOT}/system"
    "${MERDENOS_ROOT}/system/GUI"
    "${MERDENOS_ROOT}/system/shell"
    "${MERDENOS_ROOT}/system/setup"

    "${MERDENOS_ROOT}/langs/MerdenLanguage"
    "${MERDENOS_ROOT}/langs/Python"
)

# tklibcxx


set(TKLIBCXX_DIR "${MERDENOS_ROOT}/stdlib/tklibcxx")

if(EXISTS "${TKLIBCXX_DIR}/include")

    target_include_directories(merden_kernel PRIVATE
        "${TKLIBCXX_DIR}"
        "${TKLIBCXX_DIR}/include"
        "${TKLIBCXX_DIR}/vector/include"
    )

    set(TKLIBCXX_SOURCES
        "${TKLIBCXX_DIR}/memory/src/new/newfns.cpp"
        "${TKLIBCXX_DIR}/string/src/bits/char_traits.cpp"
    )

    foreach(SOURCE IN LISTS TKLIBCXX_SOURCES)
        if(NOT EXISTS "${SOURCE}")
            message(FATAL_ERROR
                "TKlibcxx source missing: ${SOURCE}")
        endif()
    endforeach()

    add_library(merden_tkstdcxx STATIC
        ${TKLIBCXX_SOURCES}
    )

    target_include_directories(merden_tkstdcxx PUBLIC
        "${TKLIBCXX_DIR}"
        "${TKLIBCXX_DIR}/include"
        "${TKLIBCXX_DIR}/vector/include"
    )

    target_compile_options(merden_tkstdcxx PRIVATE
        -m32
        -ffreestanding
        -fno-pie
        -fno-pic
        -fno-exceptions
        -fno-rtti
        -fno-stack-protector
        -nostdinc++
    )

    target_link_libraries(merden_kernel PRIVATE
        merden_tkstdcxx
    )

else()

    message(WARNING
        "TKlibcxx submodule not initialized. "
        "Building without TKlibcxx.")

endif()

# Compiler flags


target_compile_options(merden_kernel PRIVATE

    $<$<COMPILE_LANGUAGE:C,CXX>:-m32>
    $<$<COMPILE_LANGUAGE:C,CXX>:-ffreestanding>
    $<$<COMPILE_LANGUAGE:C,CXX>:-fno-pie>
    $<$<COMPILE_LANGUAGE:C,CXX>:-fno-pic>
    $<$<COMPILE_LANGUAGE:C,CXX>:-fno-stack-protector>

    $<$<COMPILE_LANGUAGE:C,CXX>:-mno-sse>
    $<$<COMPILE_LANGUAGE:C,CXX>:-mno-sse2>
    $<$<COMPILE_LANGUAGE:C,CXX>:-mno-mmx>

    $<$<COMPILE_LANGUAGE:C,CXX>:-fno-strict-aliasing>
    $<$<COMPILE_LANGUAGE:C,CXX>:-fno-delete-null-pointer-checks>
    $<$<COMPILE_LANGUAGE:C,CXX>:-fwrapv>

    $<$<COMPILE_LANGUAGE:C,CXX>:-O${MERDENOS_OPT_LEVEL}>

    $<$<COMPILE_LANGUAGE:C,CXX>:-fexec-charset=CP1251>
)

target_compile_definitions(merden_kernel PRIVATE
    FS_NAMES_CP1251
)

# C++ specific flags
target_compile_options(merden_kernel PRIVATE

    $<$<COMPILE_LANGUAGE:CXX>:-fno-exceptions>
    $<$<COMPILE_LANGUAGE:CXX>:-fno-rtti>
    $<$<COMPILE_LANGUAGE:CXX>:-fno-threadsafe-statics>
    $<$<COMPILE_LANGUAGE:CXX>:-fno-use-cxa-atexit>
)

# Linker

set(KERNEL_LINKER_SCRIPT
    "${MERDENOS_ROOT}/kernel/linker/linker.ld")

target_link_options(merden_kernel PRIVATE

    -m32
    -nostdlib
    -no-pie

    "-Wl,-m,elf_i386"
    "-Wl,-T,${KERNEL_LINKER_SCRIPT}"
    "-Wl,--build-id=none"
    "-Wl,-Map,${CMAKE_CURRENT_BINARY_DIR}/kernel.map"
)

target_link_libraries(merden_kernel PRIVATE
    gcc
)

set_target_properties(merden_kernel PROPERTIES

    OUTPUT_NAME "kernel"
    SUFFIX ".bin"

    RUNTIME_OUTPUT_DIRECTORY
        "${CMAKE_BINARY_DIR}/bin"

    LINK_DEPENDS
        "${KERNEL_LINKER_SCRIPT}"
)

message(STATUS "MerdenOS kernel target configured")
message(STATUS "Kernel linker script: ${KERNEL_LINKER_SCRIPT}")
message(STATUS "Kernel optimization: -O${MERDENOS_OPT_LEVEL}")

# maksm_y(https://github.com/maksym0maksym-art) the gay