### Basic

`!tb` - This is the prefix. All commands should lead with this followed by a space. For example: `!tb show`

`!tb help` - Get a list of commands.

`!tb show` - List all tallies created in this channel.

`!tb details [name]` - Get details of a tally.

`!tb get [name]` - Same as above.

`!tb suggest [suggestion]` - Make a suggestion directly to support channel.

`!tb bug [bug report]` - Make a bug report directly to the support channel.

`!tb report [bug report]` - Same as above.

### Manage

`!tb create [name] [description]` - Add a new tally with a **required** name and _optional_ description.

`!tb add [name] [description]` - Same as above.

`!tb keyword [name] [keyword] [description]` - Every time the keyword is found, it will bump the tally automatically.

`!tb kw [name] [keyword] [description]` - Same as above.

`!tb describe [name] [description]` - Update a tally with a new description.

`!tb update [name] [description]` - Same as above. 

`!tb delete [name]` - Delete a tally.

`!tb rm [name]` - Same as above.

`!tb bump [name]` - Bump a tally's counter.

`!tb bump [name] [amount]` - Bump a tally a certain amount.

`!tb dump [name]` - ~~Decrease~~ Dump your tally one point!

`!tb dump [name] [amount]` - Dump a tally a certain amount.

### Admin

`!tb empty [name]` - Empty a tally, setting counter to 0.

`!tb set [name] [amount]` - set a tally to a specified amount

**note:** I have on my wishlist to write a permissions feature. These most likely will be admin-only once that is complete.