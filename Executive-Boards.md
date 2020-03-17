## Introduction

Each **executive board** shows all the officers running Gamespawn for a particular school year, along with the name, email, officer position, and profile image of each officer. The executive boards are shown in the [About page](https://gamespawn.github.io/about.html).

![Executive Board Image](https://github.com/gamespawn/gamespawn.github.io/blob/master/img/wiki/executive_board_1.png)

## Adding a New Executive Board

1. Under `img/about`, upload the new officers' profile images. I recommend following the file naming convention of `first-last.extension`. You don't need to upload new profile images for continuing officers.
2. Under `_data/officers`, duplicate one of the existing `Executive Board ''-'' .csv` files. Rename the file according to the school year (e.g., `Executive Board 2020-2021.csv`)
3. Modify the file to reflect your new officers. 
   - Each row represents one officer. 
   - The order of the rows determines the order in which they'll appear on the webpage. The officer in the first row will appear first. The officer in the last row will appear last.
   - The image path should match the path of the image you uploaded in the `img/about` directory. Heads up: these paths are relative to the `img/` directory.

![Code](https://github.com/gamespawn/gamespawn.github.io/blob/master/img/wiki/executive_board_2.png)

## Showing the Executive Board on the website

Jekyll automatically searches through the `_data/officers` directory for new files, so you don't have to do anything special. The website will automatically render new executive boards found in the `_data/officers` directory.