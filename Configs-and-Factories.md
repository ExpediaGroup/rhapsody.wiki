Many of the Configs used to configure Publishers, Subscribers, and Transformers are created using extensions of [ConfigFactory](../blob/master/core/src/main/java/com/expediagroup/rhapsody/core/factory/ConfigFactory.java). This Factory is essentially a glorified key-value Map decorated with the ability to override configurations via environment variables.

### Overrides

Configurations can be overridden by adding environment variables prefixed with `config.override.`. In addition, additive overrides can be accomplished by adding environment variables prefixed with `config.override.<specifier>` where `specifier` is defined by the extension of `ConfigFactory` being used.

### Randomization

Configurations can also be conditionally randomized by pairing a particular configuration, `property: value`, with an additional configuration of `config.override.(<specifier>.)property.randomize: true`, which will (at Config creation time) randomize the value by appending a random UUID to it.