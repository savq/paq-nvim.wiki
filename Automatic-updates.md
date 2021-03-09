If you want to update your packages automatically every so often, you could use
Lua to check the time on startup and if some period of time has passed, run
`Paq.update()`.

Here's a rough draft that stores the current time in a file, and compares it
wit the current time on start-up:

```lua
vim.cmd 'packadd! paq-nvim'
local Paq = require('paq-nvim')

-- Add your packages...
Paq.paq 'alice/foo'
Paq.paq 'bob/bar'

-- One week in seconds
local interval = 604800 

-- Create a new timestamp, os.time returns the current UNIX epoch time
local new_time = os.time()

-- Read old timestamp
local time_file = io.open('paq_update_time', 'r+')
local prev_time = time_file:read()

if prev_time then
    if new_time >= prev_time + interval then
        Paq.update()
        -- Write new timestamp in file
        time_file:write(new_time)
    end
else
    -- If there's no timestamp, write the new one
    time_file:write(new_time)
end

-- Close file
time_file:close()
```

You can get fancy and replace the Lua built-in functions with the more accurate (and portable) libuv functions.


## But… why?

I don't know man, the point is that you _can_ do it.
