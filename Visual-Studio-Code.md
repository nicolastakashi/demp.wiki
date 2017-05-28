# PHP Debug Extension

This extension is a debug adapter between VS Code and XDebug by Derick Rethan.

To install the extension simply follow the following instructions: Press F1, type ext install php-debug

## Configuration

After installing the extension mentioned above, we need to perform the configuration in the launch.json file to be able to debug the code that is inside our container.

The file mentioned above should look like the example below:


```
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "XDebug",
            "type": "php",
            "request": "launch",
            "port": 9000,
            // Path to your source in container
            "serverSourceRoot": "/var/www/html",
            // Path to your local source
            "localSourceRoot": "${workspaceRoot}/src"
        }
    ]
}