If an event in MicroBus triggers multiple handlers the handlers can be invoked in either a asynchronous or synchronous manner. Using the `BusSettings` class you can set the HandlerConcurrency to either option.

    var settings = new BusSettings() {
        HandlerConcurrency = Synchronization.Syncronous
    }

Then to apply the settings, pass them along with Registering MicroBus.

    containerBuilder.RegisterMicroBus(builderBuilder, settings);