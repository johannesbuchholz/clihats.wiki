The general concept follows a rather functional style in which a command-line interface is represented by a set of methods. Each method models one task like printing the program version, loading data from a file or sending a web-request. A task may require additional input like a filename, a web-address or credentials. These are provided by the user via options.

A CliHats command-line interface is represented by one `Commander`. One commander possesses a collection of `Command` objects. Each command consists of one `Instruction` representing a task and a list of `AbstractOptionParser` objects. Option parsers are responsible for extracting values from the command-line arguments and make them available to the command being executed.

Although CliHats offers these structures as public classes which may be constructed "by hand", CliHats also comes with an annotation processor, automatically creating commanders, commands and option parsers based on annotations. One may fall back to manually defining a commander when more control over the configuration is required.

As an example, the generated implementation of the "Quickstart" example "Hello, World!" commander looks like this

```
Commander.forName("hello-world-clihats")
        .withDescription("A simple \"Hello, World!\" program to demonstrate the capabilities of CliHats.")
        .withCommands(
                Command.forName("say-hello")
                        .withInstruction(args -> HelloWorldCliHats.sayHello())
                        .withDescription("Simply prints \"Hello, World!\""),
                Command.forName("say-hello-to-person")
                        .withInstruction(args -> HelloWorldCliHats.sayHelloToPerson((String) args[0], (Boolean) args[1]))
                        .withDescription("Prints a greeting to the specified name.")
                        .withParsers(
                                OptionParsers.valued("-n").withAliases("--name").isRequired(true).withDescription("the name to greet."),
                                OptionParsers.flag("-p").withAliases("--polite").withFlagValue("true").withDefault("false").withMapper(new BooleanMapper()).withDescription("if true, additionally prints \"Nice to meet you!\".")));

```