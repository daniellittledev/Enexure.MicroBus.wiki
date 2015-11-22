When registering MicroBus if you have multiple event handlers registered for a single message you can choose to have handlers run in serial or parallel.

    containerBuilder.RegisterMicroBus(builder => builder, new BusSettings() {
        DisableParallelHandlers = true
    });