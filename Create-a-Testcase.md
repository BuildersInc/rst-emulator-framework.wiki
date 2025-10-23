# Test Case Structure

A _test case_ includes one or more _events_.  
These _events_ represent the system states to be verified.

If all _events_ associated with a _test case_ pass, the _test case_ itself is considered passed.

Each _event_ also has one or more _preconditions_.  
These must be met before the event can be executed or verified.  
An _event_ can therefore only be fulfilled once all its _preconditions_ have been satisfied.

# Creating a Test Case

## Creating `testcase.py`

To create a _test case_, you need to create a file named `testcase.py`.  
In this Python file, the test configuration is defined.

This script must contain three attributes, one of which is optional.

### `TEST_DEPENDENCIES: List[str]`

A list containing the package names that should be additionally installed for this test case.  
This parameter is optional.

### `TEST_UC_CONFIG: RSTEmulationConfig`

This configuration defines the required assembler flags and memory areas.  
The `default_config()` function generates a configuration that is tailored for the TM4C123GH6PM chip.

### `TESTCASE = Testcase()`

The `Testcase` class must be instantiated.  
It will later be populated with _events_.

## Creating an Event

```py
LED_WHITE = 0x02 | 0x04 | 0x08

class LEDWhite(IOEvent):
    """
    Check if LED is white
    """
    def pass_condition(self, emulation: UnicornEngine):
        return emulation.mask_is_set(self.gpio_bank.DATA, LED_WHITE)

led_event = LEDWhite(
    direction=Direction.OUTPUT,
    gpio=APB_GPIO_PORT_F,
    port=LED_WHITE,
    event_name="LED_EVENT",
    time_delay=timedelta(seconds=1)
)


This creates an LEDWhite event.  
After one second has passed since the start of the simulation, it checks whether the necessary pins for the LED_WHITE state are set in the _DATA_ register.

### Creating Preconditions

To add a precondition to a test, a _PreCondition_ class must be implemented.

```py
class GpioPortFDenLED(PreCondition):
    """
    Example Precondition
    """
    def check_pre_condition(self, emulation: UnicornEngine) -> bool:
        return emulation.mask_is_set(APB_GPIO_PORT_F.DEN, LED_WHITE)
```

In this example, the code checks whether the _DEN_ port has the specified bits set.

The precondition is then added using:  
```py
led_event.add_precondition(GpioPortFDenLED("DEN Check: LED"))
```

### Attaching the Event

The event is then added to the test case using:  
```py
TESTCASE.attach_event(led_event)
```

