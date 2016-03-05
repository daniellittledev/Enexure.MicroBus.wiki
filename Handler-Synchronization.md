If an event in MicroBus triggers multiple handlers the handlers can be invoked in either a asynchronous or synchronous manner. Using the `BusSettings` class you can set the HanlderConcurrency to either option.

    var settings = new BusSettings() {
        HanlderConcurrency = Synchronization.Syncronous
    }

Then to apply the settings, pass them along with Registering MicroBus.

    containerBuilder.RegisterMicroBus(builderBuilder, settings);