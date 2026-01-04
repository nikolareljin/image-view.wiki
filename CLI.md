Usage:
	./target/release/image-view <image-path> [options]
	./target/release/image-view -g [path]

Options:
	-w <width>     Set max width
	-h <height>    Set max height
	-a             Render ASCII art (grayscale)
	-c             Render ASCII art with color
	-g [path]      Gallery mode (left/right to navigate, q to quit, Ctrl+C to copy)
	--help         Show this help message

Gallery mode controls:
	Left/Right     Previous/next image
	Ctrl+C            Copy full path of current image
	q              Quit gallery

Environment variables:
	COLUMNS        Override detected terminal width
	LINES          Override detected terminal height

Examples:
	./target/release/image-view ./my_image.png -w 100 -h 40
	./target/release/image-view -g
	./target/release/image-view -g ./images
