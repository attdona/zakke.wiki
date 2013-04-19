The following Contiki files have to be modified to run Zakke demo mote:

    sensors.c
    process.c
 
The modifications are not due because of Contiki bugs, but they are necessary because some problems arose with the sdcc compiler toolchain.

I suspect the presence of sdcc bugs.

Help from sdcc developers will be really appreciated.

The sdcc version that reproduces these bugs are:

1. a recent snapshot, sddc -v: *SDCC : mcs51 3.2.1 #8457 (Apr 12 2013) (CYGWIN)*
2. the 3.2.0 version
3. the 3.0.0 version

The patched files are located in platform/cc1110mdk

### sensors.c

The original Contiki PROCESS_THREAD sensor_processes is:

    PROCESS_THREAD(sensors_process, ev, data)
    {
      static int i;
      static int events;

      PROCESS_BEGIN();

      sensors_event = process_alloc_event();
      for(i = 0; sensors[i] != NULL; ++i)
      {
        sensors_flags[i] = 0;
        sensors[i]->configure(SENSORS_HW_INIT, 0);
      }

      num_sensors = i;
      ...

For some reasons this code has to be modified with a local variable counter to work properly:

    PROCESS_THREAD(sensors_process, ev, data)
    {
      static int i;
      int8_t j;

      static int events;

      PROCESS_BEGIN();

      sensors_event = process_alloc_event();

      for(j = 0; sensors[j] != NULL; ++j)
     {
        sensors_flags[j] = 0;
        sensors[j]->configure(SENSORS_HW_INIT, 0);
     }

     num_sensors = j;



This consumes 1 byte of precious stack space.
And more, other Contiki code may have to be changed.

### process.c

This seems a problem with module operator.

The do_event() function (line 271) 

        /* Since we have seen the new event, we move pointer upwards
           and decrese the number of events. */
        fevent = (fevent + 1) % PROCESS_CONF_NUMEVENTS;

has to be modified with:

        fevent = fevent + 1;
        if (fevent == PROCESS_CONF_NUMEVENTS)
          fevent = 0;

otherwise a reset trigger is generated.

### sdcc setup

Sdcc was built from sources on **Windows cygwin** platform.

The paragraph 2.4.4 of the [sdcc manual](http://sdcc.sourceforge.net/doc/sdccman.pdf): Building SDCC using Cygwin and Mingw32 was followed.

The configuration has been setup as follows:

    ./configure --disable-z80-port --disable-z180-port --disable-r2k-port \
        --disable-r3ka-port --disable-gbz80-port \
        --disable-avr-port --disable-ds390-port --disable-ds400-port \
        --disable-hc08-port --disable-s08-port --disable-pic-port \
        --disable-pic16-port --disable-xa51-port \
        --disable-pic14-port --build=i686-pc-cygwin

Before compiling (make) the file device/lib/Makefile was edited:
 `small-mcs51-stack-auto` replaced with `model-mcs51-stack-auto`

For the long story see [this thread](http://comments.gmane.org/gmane.os.contiki.devel/6818)


## Holes into the binary image


Inspecting mote.map it can be see that a strange waste of flash space of about 2.5k
(random_init() is 16 bytes long):

    ...
    C:   00006CFA  _random_rand                       random
    C:   00006D10  _random_init                       random
    C:   00007717  _ctimer_init                       ctimer
    C:   00007747  _ctimer_set                        ctimer
    C:   000078B3  _ctimer_reset                      ctimer
    ...

The memory wasted is precious because the contiki kernel occupies most of the space on this little chip.