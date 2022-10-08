# Platform with a default clock

> This is needed to test a module that need, e.g. `platform.default_clk_frequency`, during its elaboration.

```python
class DummyPlatformWith10HzDefaultClock(Platform):
    default_clk = "clk10"
    connectors = []
    resources = [
        Resource("clk10", 0, Pins("Whatever", dir="i"), Clock(10)),
    ]
    required_tools = []

    def toolchain_prepare(self, fragment, name, **kwargs):
        return None
```