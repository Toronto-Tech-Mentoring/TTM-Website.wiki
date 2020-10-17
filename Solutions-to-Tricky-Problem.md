### This page lays out some tricky problems that we have encountered during development and the solution(s) that we found to tackle those problems.

***

### Problem: How to share the navigation bar and footer across all pages?

### Solution
We know that every page will share a similar layout (navigation bar and footer). Therefore, we proceeded by creating a MainLayout component that contains the navigation bar and footer component and wraps the {children} props in between them. The {children} props simply represent the content (body) of all the pages. 

To see the code, go to src/layout/MainLayout.js
***

