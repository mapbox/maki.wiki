There are three steps to adding a Maki icon to the site.

1. Export __maki-icons.svg__ as a .png replacing __images/icon-sprite.png__
2. Edit the __maki.json__ file and create a new object with:
	- the icon name
	- the icon filename
	- tags to describe the icon
3. Edit __maki-sprite.css__. for the site to load fast we make a single request to this
image and background-position the pixel coordinates of the icon. add a new line in this
css file and using the icon filename (eg. train) add:

	`li.train { background-position: 24px 24px; }`