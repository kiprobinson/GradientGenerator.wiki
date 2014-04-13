There are a few configuration variables that are `defined`'d at the top of the file. These should only need to be set once, and used for all generated gradients.

### CACHE_DIR
This is the directory in which generated gradients will be stored. The gradient generator uses a cache so that the server does not have to continually re-generate the original image. This directory must have rwx privileges.

Default value: `$_SERVER['DOCUMENT_ROOT'] . '/../gradient_cache'`

### MAX_CACHE_SIZE
The maximum disk space which will be used, in bytes, by the cache directory.

Default value: `5*1024*1024` (5 MB)

### MIN_WIDTH

The minimum width of the gradient. Mainly applicable to horizontal or vertical gradients. This does not need to be large, because the gradient will be used as a repeated background.

Default value: `4`

### MIN_LENGTH

The minimum acceptable value for the `length` parameter.

Default value: `4`

### MAX_LENGTH

The maximum acceptable value for the `length` parameter.

Default value: `9999`

### ERR_DIFFUSION

Whether or not to use [[error diffusion]]. Should be `0` or `1`

Default value: `1`