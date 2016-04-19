# Drupal 8 Team Challenge: RandomBlockViewer

## Focus

Create a block type that can reference multiple blocks, and view a random block from the references on each page.
Each block reference can have a number to indicate the chance that this block is viewed.

## Usage Scenario

1. Administrator create an instance of "RandomBlockViewer" block at `/administration/structure/blocks` page.
2. Administrator choose a set of blocks that are available to be included by this "RandomBlockViewer" instance. Also administrator configure the region and which pages that this instance will appear at.
3. Users with permission to view this block will see a random block of the list of block references on each page reload.

## Development Checklist

List of tasks to complete before starting development.
1. Module Name
2. Block Label and Machine name
3. Routes(?)

## Development Steps

1. Create custom module
2. Create custom block plugin
3. Create form with entity reference widget

   * Entity reference should have "Add more" using ajax.
4. Get list of available blocks
5. On block view, choose random block
6. Render the random picked block

## Test Cases

1. Block exists and can be selected through the UI
2. Select existing blocks as option pool for the Block
3. Displayed block, renders a random block from option pool