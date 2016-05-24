# Galileo Gen2 GPIO Example

## Introduction

This document describes an example program that demonstrates the use of General Purpose I/O (GPIO) on a Intel Galileo Gen2 board.  It uses the VxWorks-7 GPIO interface to blink a LED attached to the board.

## Required Hardware

In order to run this example you need an Intel Galileo Gen2 board connected to the Helix Application Cloud.

## Create the Project

From the Helix App Cloud select __Create new project__. When the dialog box appears, enter a __Project name__, and select the _GalileoGPIO_ example from the drop-down of __Project templates__.


## Description

Most of the pins on the Galileo Gen2 Arduino interface have multiple functions.  IO Pin 13 is no exception.  So, before we can start blinking the LED we need to get the proper signal routed to the pin.  This table shows the setup we need:

| GPIO PIN | Direction | Value  |
|:--------:|:---------:|:------:|
|30        | Output    | 0      |
|46        | Output    | 0      |
|07        | Output    | LED    | 

In order to reduce the amount of typing required, the example provides a few functions to perform repetitive operations.  These are implemented in gpioutils.c:

* `int gpio_alloc(int gpionum)` - Allocates (exports) the requested GPIO
* `int gpio_dealloc(int gpionum)` - Deallocates (unexports) the requested GPIO
* `int gpio_set_direction(int gpionum, char *direction)` - Set the request GPIO pin to either "in" or "out"
* `int gpio_write_pin(int gpionum, char *value)` - Sets the requested GPIO output pin to logic "1" or "0"
 
All of these functions return a 0 if they succeed or non-zero if they fail.

The program starts in main.c `main()`.  It will allocate the GPIO pins needed, set them according to the table above, and then execute a loop that turns the LED connected to IO13 on and off.


### Step 1 - Allocate the Required Pins

According to the table, we need three GPIO pins to blink the LED: 30, 46, and 7.  The first block of code in main.c allocates them. The `gpio_alloc()` call (implemented in gpioutils.c) will do this for us.

``` cpp
 if (gpio_alloc(30))    /* Create /sys/class/gpio/gpio30 (Internal MUX) */
        err_exit();
        
    if (gpio_alloc(46))  /* Create /sys/class/gpio/gpio46 (Internal MUX) */
        err_exit();
        
    if (gpio_alloc(7))  /* Create /sys/class/gpio/gpio7  (Arduino IO13) */
        err_exit();
        
```

### Step 2 - Set the GPIO Pin Direction and Value

Now that we have the GPIO pins, we need to set pins 30 and 46 to both be outputs and logic 0.  Additionally, we need to set GPIO 7 to an output since it's actually hooked up to the LED.  Again we will use a couple of functions implemented in gpioutils.c called `gpio_set_direction()` and `gpio_pin_write()`.

``` cpp
   if (gpio_set_direction(30, "out"))
        err_exit();
    
    if (gpio_write_pin(30, "0"))
        err_exit();
```
You will find the same code for GPIO 46 and GPIO 7 in main.c.

### Step 3 - Blink the LED

Finally, GPIO 7 is the signal that actually connects to IO13 and the LED on the Galileo board.  By repeatedly calling `gpio_write_pin()` with some delay in between we get the blinking LED:

``` cpp
  for (i=0; i < 10; i++)
        {
        if (gpio_write_pin(7, "0"))    /* Turn the LED off */
            err_exit();

        sleep(1);                      /* Wait ~1 second */
        
        if (gpio_write_pin(7, "1"))    /* Turn the LED on */
            err_exit();

        sleep(1);
        }
```
### Step 4 - Wait a minute I can't see it!

Before you panic look carefully for the surface mount LED next to the USB host connector (the big USB connector).  The LED is buried in there. 

![](https://github.com/wind-river-vxworks7/vxw-galileo2-gpio-app/blob/master/images/intel-galileo-gen2-Led.png)

## Further Reading

Most of the physical pins on the Galileo Gen2 Board can perform more than one function.  The GPIO device driver is used to "steer" signals through various multiplexers and level-shifters to accomplish this.  Here are some good references:

* [Emutex Labs Getting Started With Intel Galileo Gen 2](http://www.emutexlabs.com/component/content/article?id=203:getting-started-with-intel-galileo-gen-2) This is a great page that describes how to use the board from Arduino or Linux.  VxWorks-7 follows what it says about Linux.
* [Galileo Gen2 Schematics](http://download.intel.com/support/galileo/sb/galileo_fabh_schem_120514.pdf) for those like "Luke" that "use the source".   



