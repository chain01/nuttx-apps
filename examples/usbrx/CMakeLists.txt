# ##############################################################################
# apps/examples/usbrx/CMakeLists.txt
# ##############################################################################

if(CONFIG_EXAMPLES_USBRX)
  nuttx_add_application(
    MODULE
    ${CONFIG_EXAMPLES_USBRX}
    NAME
    ${CONFIG_EXAMPLES_USBRX_PROGNAME}
    SRCS
    usbrx_main.c
    STACKSIZE
    ${CONFIG_EXAMPLES_USBRX_STACKSIZE}
    PRIORITY
    ${CONFIG_EXAMPLES_USBRX_PRIORITY})
endif()
