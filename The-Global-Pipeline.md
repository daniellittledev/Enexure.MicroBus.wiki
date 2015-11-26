The Pipeline is a fundamental concept in MicroBus that allows you to easily tackle cross cutting concerns within an application. Life in MicroBus could start with a command, and it is a common pattern for a command to then raise an event. Other times life may start with an Event such as in the case of a Saga. 

    var starterPipeline = new Pipeline()
        .AddHandler<TransactionHandler>();

    container.RegisterMicroBus(busBuilder => busBuilder
            .RegisterCommand<ExternalCommand>().To<ExternalCommandHandler>(starterPipeline)
            .RegisterEvent<DomainEvent>().To<DomainEventHandler>()
            .RegisterEvent<ExternalEvent>().To<ExternalEventHandler>(starterPipeline));

However if you're using `RegisterTypes()` to scan an assembly for Handlers you can't just give the pipeline. In this case the DomainEvent would start the TransactionHandler again, definitely not what we want. 

    container.RegisterMicroBus(busBuilder => busBuilder
            .RegisterTypes(x => x.Namespace.Contains("Messages"), starterPipeline, assembly));

Instead it would be much nicer to be able to declare a global pipeline that runs for the first message in the chain, only once per [lifetime scope](http://docs.autofac.org/en/latest/lifetime/working-with-scopes.html). Here's that that looks like in code.

    var globalPipeline = new Pipeline()
        .AddHandler<TransactionHandler>();

    container.RegisterMicroBus(busBuilder => busBuilder
            .RegisterTypes(x => x.Namespace.Contains("Messages"), assembly),
        globalPipeline );

Now you can fire any message across the Bus and it will figure out if the global pipeline needs to be run or if it's been run already.