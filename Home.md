# MSE File preparation

## Author Index format

An author index is hash map of short[] where each token (word) has a short[] associated with it.
The short[] for each token is a list of the references for that word in the particular author.

An example array for a token might look like this:
[-1, 17, 28, 57, 209, -3, 94, 210, -5, 8]

Each negative number is a new volume and each positive number is a page within that volume so the example list of references is equivalent to saying there is a reference to a word on:
\[1:17, 1:28, 1:57, 1:209, 3:94, 3:210, 5:8\]
(volume number : page number)

Some assumptions made when searching:
 - Each short[] begins with a volume number.
 - Every volume number is followed by a page number.
 - Both the volume number and the page numbers within a volume are in ascending order.