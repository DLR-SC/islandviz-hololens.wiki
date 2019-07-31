The input component is based on the [Mixed Reality Toolkit](https://github.com/microsoft/MixedRealityToolkit-Unity) and compiles input data for further processing. The `InputHandler` performs basic input validation and resolves conflicting inputs, enabling users to combine gesture and speech input seamlessly. For example, speech commands can assist users during object alignment using gestures. 

Each component that shall receive input events must implement the appropriate interface. Objects of type `IGestureInputReceiver` then receive gesture input events and objects of type `ISpeechInputReceiver` receive speech input events.

## Gesture Input

## Speech Input

The `SpeechInputListener` relies on Unity’s `DictationRecognizer` to convert an audio clip into a text string. An active internet connection is necessary for dictation services. Speech input processing can also be customized by checking the ‘External Responder’ toggle. Then, just like for the `GestureInputListener`, a custom component has to be provided to the `SpeechInputListener` that extends `BaseExternalResponder`. The custom responder component is then responsible for evaluating speech input and determining the appropriate keyword from the set of available keywords. If no custom responder is provided, the `SpeechInputListener` falls back to default input processing by simply matching input strings with all predefined keywords.

A client for a Natural Language Understanding (NLU) service, [RiQue](https://github.com/DLR-SC/RiQue), is included in the project and set as external responder by default. If you wish to use the NLU service, refer to the [documentation](https://github.com/DLR-SC/RiQue/blob/master/README.md) for setting it up. To connect to the service on the HoloLens, set the IP address of the NLU service in the initial configuration panel on startup of the IslandViz application or edit the settings configuration file prior to deployment. If the NLU client has been deactivated or the NLU service is not reachable, the `SpeechInputListener` will fall back to local input processing.

Only processes input strings followed by a predefined activation keyword are processed. The activation keyword defaults to ‘Assistant’. For example, saying …

> Assistant, please find the bundle containing the most compilation units.

… will trigger the SpeechInputListener to process the input string ‘please find the bundle containing the most compilation units’. To add new keywords, simply add a keyword to the `KeywordType` enum. Refer to the [State Management](https://github.com/DLR-SC/islandviz-hololens/wiki/statemanagement) section for mapping newly added keywords to state transitions or interactions.
