We are considering 2 different structure types: Nested Structure and Cascading Structure. Currently we are focusing on nested structure for our layout engine's design.

There are 3 types of layout calculation types:
- [Flow layout](#flow-layout)
- [Grid layout](#grid-layout)
- [Masonry layout](#masonry-layout)

# Flow Layout
Flow Layout allows the elements to float to the one side (left, right, top or bottom) of one another.
It's possible to change the direction of layout: Vertical and horizontal.

A sample of vertical flow layout:

![Vertical flow layout](images/flow-layout.png)

For example to mimic the default layout of the web pages, it's possible to set a **Flow Layout** with **Vertical Direction** and disable the **Flow Break** (Which allow to continue the elements flow in a newly allocated space (vertically or horizontally) when there's not enough room for the next element.

# Grid Layout

# Masonry Layout