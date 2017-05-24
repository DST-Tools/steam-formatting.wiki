You can set many options to the parser.

For example:

    const formatting		= require('../index.js');

    formatting.setOptions({
        /* Your Options */
    });

> **WARNING** `setOptions` overwrite **ALL** Settings. If you only want to set special options, use `setOption`!

### Complete Configuration

You can find **EXAMPLES** here: <a target="_blank" href="https://github.com/DST-Tools/steam-formatting/tree/master/Examples">github.com/DST-Tools/steam-formatting/tree/master/Examples</a>

	formatting.setOptions({
		links:		{
			whitelist:	{
				domains:	[
					'steampowered.com'
				],
				referer:	'http://test.example.com/redirect=',
				remove:		false
			},
			blank:		true
		},
		newLine:	true
	});

### Globals
| Option  	| Default 	| Possible Settings 	| Description                                	|
|---------	|---------	|-------------------	|--------------------------------------------	|
| newLine 	| `true`  	| `true`, `false`   	| Break lines automatically (`\r\n` to `<br />`) 	|
| <a href="#links-settings">links</a> 	| `Object`  	| `Object`, `false`   	| Disable Links = `false`, otherwise Object for Link-Settings 	| 

### <a id="links-settings">Links</a>
| Option  	| Default 	| Possible Settings 	| Description                                	|
|---------	|---------	|-------------------	|--------------------------------------------	|
| <a href="#links-settings-whitelist">whitelist</a> | `Object`  	| `Object`, `false`   	| Disable Whitelist = `false`, otherwise Object for whitelist-Settings 	|
| blank| `true`  	| `true`, `false`   	| Open Links in new Tab (`target="_blank"`) 	| 

### <a id="links-settings-whitelist">Links > Whitelist</a>
| Option  	| Default 	| Possible Settings 	| Description                                	|
|---------	|---------	|-------------------	|--------------------------------------------	|
| domains | `Array`  	| `Array`, `false`   	| Disable Whitelist = `false`, otherwise Array with whitelisted domains or subdomains 	|
| referer| `false`  	| `URL`, `false`   	| Non-Whitelisted domains will be open over an internal URL like `http://example.com/warning_outgoing.php?url=$URL`	| 
| remove | `false`  	| `true`, `false`   	| Remove non-whitelisted domains (`true`) or show the original formatting tag (`false`) like `[url=http://example.com/]Your Link[/url]| 