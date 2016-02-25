# raspberry pi
kan op 1 seconde:
* max 8 frames maken (en opslagen) op 640*480 pixels
* max 32 frames maken (en opslagen) op 320*240 pixels
Camera heeft ruwweg 1 sec nodig om te initialiseren (char device openen en height en width instellen)

''''
        # Import the parts we need from SimpleCV
	from SimpleCV import Camera, VideoStream
	 
	# This import is just to create the video (if you want to do something meanwhile)
	from multiprocessing import Process
	 
	# To give the correct name to the output file
	import time
	 
	# Imports to treat command line arguments 
	import sys
	import select
	import getopt
	from subprocess import call

	import time
	 
	def main(cameraNumber, camWidth, camHeight):

		# create the video stream for saving the video file
		#vs = VideoStream(fps=24, filename=outputFile, framefill=False)

		# Initialize Camera
		inittime = time.time()
		cam = Camera(cameraNumber, prop_set={"width": camWidth, "height": camHeight})
		start = time.time();
		# while the user does not press 'esc'
		for i in range(8):
			# KISS: just get the image... don't get fancy
			img = cam.getImage()

			# write the frame to videostream
			#vs.writeFrame(img)
			img.save(str(i) + ".jpeg")
		#saveFilmToDisk(BUFFER_NAME, outputFile)
		end = time.time()
		print(end - start)
		print(end - inittime)
		print(start - inittime)
	
		exit(1)
	 
	 
	def saveFilmToDisk(bufferName, outname):
		# construct the encoding arguments
		params = " -i {0} {1}".format(bufferName,outname)
	
	 
		# run avconv to compress the video since ffmpeg is deprecated (going to be).
		call('ffmpeg'+params,shell=True)
	 
	 
	if __name__ == '__main__':
		HELP_MSG = '''record.py [options]
	 
		    -c <cam NR>   If you know which cam you want to use: set it here, else the first camera available is selected 
	 
		    -x <cam Width>    The width of camera capture. Default is 640 pixels
		    --width
	 
		    -y <cam Height>   The height of camera capture. Default is 480 pixels
		    --height
	 
		    -o <output>       The name of the output file. Default is the timestmp
		    --output    
	 
		    -h <help>     Show this message
		    '''
	 
	 
		camNR = 0
		width = 320
		height = 240
	 
		try:
		    opts, args = getopt.getopt(sys.argv,"hx:y:o:c:",["width=","height=", "output="])
		except getopt.GetoptError:
		    print HELP_MSG
		    sys.exit(2)
	 
		# Get the specified command line arguments  
		for opt, arg in opts:
		    if opt == '-h':
		        print HELP_MSG
		        sys.exit()
		    elif opt in ("-x", "--width"):
		        width = arg
		    elif opt in ("-y", "--height"):
		        height = arg
		    elif opt in ("-c"):
		        camNR = arg
		    elif opt in ("-o", "--output"):
		        outname = arg
	 
		# Finally let's start
		main(camNR, width, height)
''''