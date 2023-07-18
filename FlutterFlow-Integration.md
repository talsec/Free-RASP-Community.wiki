This page provides you all necessary information about freeRASP integration for [FlutterFlow](https://flutterflow.io). Please, read it carefully. If you have question, don't hesitate to open an issue.

## Content of page
- Importing freeRASP action from marketplace
- Providing configuration
- Providing callbacks
- Limitations

## Importing freeRASP from marketplace

## Providing configuration
freeRASP action needs TalsecConfig for work. TalsecConfig is a [custom data type](https://docs.flutterflow.io/data-and-backend/custom-data-types) that stores application-specific data.

**At least** three parameters must be provided to properly initialize TalsecConfig:
- watcherMail
- isProd
- androidConfig, iosConfig

This guide focuses on explaining how to obtain these parameters within the FlutterFlow client, rather than covering their usage.

For detailed information on the usage of these parameters, please refer to the following link: [Example](example.org).

## Providing callbacks

## Limitations