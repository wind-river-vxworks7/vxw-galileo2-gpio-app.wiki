# Galileo Gen 2 GPIO Example

This example program demonstrates the use of general purpose I/O (GPIO) on an Intel Galileo Gen 2 board. It uses the VxWorks 7 GPIO interface to blink an LED attached to the board.

## Required Hardware

* an Intel Galileo Gen 2 board connected to Helix App Cloud

## Create the Project

1. From Helix App Cloud, select **Create new project**. 
2. When the dialog box appears, enter a project name, and select the **Galileo GPIO** example from the Project templates drop-down.

## Description

Most of the pins on the Galileo Gen 2 Arduino interface have multiple functions; IO pin 13 is no exception. Therefore, before you can start blinking the LED, you must get the proper signal routed to the pin. The following table shows the setup:

| GPIO PIN | Direction | Value  |
|:--------:|:---------:|:------:|
|30        | Output    | 0      |
|46        | Output    | 0      |
|07        | Output    | LED    | 

To reduce the amount of typing required, the example provides a few functions to perform repetitive operations. The functions are implemented in **gpioutils.c**:

* **int gpio_alloc(int gpionum)** - Allocates (exports) the requested GPIO.
* **int gpio_dealloc(int gpionum)** - Deallocates (unexports) the requested GPIO.
* **int gpio_set_direction(int gpionum, char *direction)** - Sets the request GPIO pin to either "in" or "out".
* **int gpio_write_pin(int gpionum, char *value)** - Sets the requested GPIO output pin to logic "1" or "0".
 
These functions return a 0 if they succeed, or non-zero if they fail.

The program starts in **main( )** function of **main.c **. The example allocates the GPIO pins needed, sets them according to the table above, and executes a loop that turns the LED connected to IO13 on and off.

## Procedure
### Step 1: Allocate the Required Pins

As per the table, you need three GPIO pins to blink the LED: 30, 46, and 7. The first block of code in **main.c** allocates these pins. The **gpio_alloc( )** call (implemented in **gpioutils.c**) does this work for you.

``` cpp
 if (gpio_alloc(30))    /* Create /sys/class/gpio/gpio30 (Internal MUX) */
        err_exit();
        
    if (gpio_alloc(46))  /* Create /sys/class/gpio/gpio46 (Internal MUX) */
        err_exit();
        
    if (gpio_alloc(7))  /* Create /sys/class/gpio/gpio7  (Arduino IO13) */
        err_exit();     
```

### Step 2: Set the GPIO Pin Direction and Value

Now that you have the GPIO pins allocated, set pins 30 and 46 to be outputs and logic 0. Additionally, set GPIO 7 to an output because it is hooked up to the LED. Again, you use functions implemented in **gpioutils.c**, **gpio_set_direction( )** and **gpio_pin_write( )**.

```

   if (gpio_set_direction(30, "out"))
        err_exit();
    
    if (gpio_write_pin(30, "0"))
        err_exit();
```

The same code for GPIO 46 and GPIO 7 appears in **main.c**.

### Step 3: Blink the LED

Finally, GPIO 7 is the signal that connects to IO13 and the LED on the Galileo board. By repeatedly calling **gpio_write_pin( )** with some delay, you get a blinking LED:

``` 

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

### Wait a Minute, I Can't See It!

Before you panic, look carefully for the surface mount LED next to the USB host connector (the big USB connector).  The LED is buried in there. 

![](https://github.com/wind-river-vxworks7/vxw-galileo2-gpio-app/blob/master/images/intel-galileo-gen2-Led.png)

## Additional Information 

Most of the physical pins on the Galileo Gen 2 board can perform more than one function. The GPIO device driver is used to "steer" signals through various multiplexers and level-shifters to accomplish this. For more information, see the following references:

* [Emutex Labs Getting Started With Intel Galileo Gen 2](http://www.emutexlabs.com/component/content/article?id=203:getting-started-with-intel-galileo-gen-2) This is a great page that describes how to use the board from Arduino or Linux. (Use the documentation for Linux as a guideline for VxWorks 7.)
* [Galileo Gen2 Schematics](http://download.intel.com/support/galileo/sb/galileo_fabh_schem_120514.pdf) (If you're like "Luke" and you want to "use the source".)  


