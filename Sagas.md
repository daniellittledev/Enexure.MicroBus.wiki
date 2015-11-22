Currently MicroBus only support an in memory data store for Sagas. 

Register the Saga

	var container = builder
		.RegisterSagas()
		.RegisterMicroBus(busBuilder => busBuilder.RegisterSaga<TestSaga>(new FinderList()
			.AddSagaFinder<FinderA>()
			.AddSagaFinder<FinderB>()
			.AddSagaFinder<FinderC>()
		))
		.Build();

Create the Saga finders, these lookup the Saga based on the message received.

        public class FinderA : ISagaFinder<TestSaga, SagaStartingAEvent>
	{
		private readonly ISagaRepository store;

		public FinderA(ISagaRepository store)
		{
			this.store = store;
		}

		public async Task<TestSaga> FindByAsync(SagaStartingAEvent message)
		{
			return (TestSaga) await store.GetAsync(message.Identifier);
		}
	}

Send the messages to MicroBus

	await bus.Publish(new SagaStartingAEvent() { Identifier = id });

	await bus.Publish(new SagaEndingEvent() { Identifier = id });