We are considering 2 different structure types: Nested Structure and Cascading Structure. Currently we are focusing on nested structure for our layout engine's design.

# Layout Calculation
There are 3 types of layout calculation types:
- [Flow layout](#flow-layout)
- [Grid layout](#grid-layout)
- [Masonry layout](#masonry-layout)

## Flow Layout
Flow Layout allows the elements to float to the one side (left, right, top or bottom) of one another. It's a 1-dimensional system, meaning it can only manipulate one direction unlike [grid layout](#grid-layout) which can handle both direction.
It's possible to change the direction of layout: Vertical and horizontal.

A sample of vertical flow layout:

![Vertical flow layout](images/flow-layout.png)

For example to mimic the default layout of the web pages, it's possible to set a **Flow Layout** with **Vertical Direction** and disable the **Flow Break** (Which allow to continue the elements flow in a newly allocated space (vertically or horizontally) when there's not enough room for the next element.

## Grid Layout
It is a 2-dimensional system. It work likes it's name: It's a grid based layout system. It's very powerful.
It consists of two parts: a container and a grid-item.

A sample of grid layout:

![Grid layout](images/grid-layout.png)

## Masonry Layout
Masonry layout system is an extended version of [flow layout](#flow-layout) system. It's still 1-dimensional. But it's calculation is different in the dimension we don't handle. The size of the alternate dimension is not fixed: Simply, it lets elements to float in everyway possible.

A sample of masonry layout:

![Masonry layout](images/masonry-layout.png)
