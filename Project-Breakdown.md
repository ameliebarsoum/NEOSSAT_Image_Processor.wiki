## 1. Pre-processing:
* Data Collection: Establish a mechanism to download or access images from NEOSSat. Depending on data size, you may need substantial storage.
* Data Cleaning: Handle corrupted or incomplete images.
* Calibration: If necessary, subtract the dark frames and divide by flat frames to calibrate the images.
* Reference Image Creation: Build "normal" dataset of space images. This serves as our baseline to detect anomalies.

### 1.1 Data Collection: 
Download Solutions:

* Web Scraping: Write a Python script to automate regularly fetching the FITS files. Use web scraping techniques to automatically download the FITS files, Python offers several libraries for web scraping. The most commonly used one is BeautifulSoup, often in combination with requests.

* Metadata Collection: FITS files often contain headers with valuable metadata (like date, observation coordinates, equipment details). Ensure we extract and store this information for each image.

Storage Solutions:

* Local Storage: If the volume of data is manageable, dedicated servers with RAID configurations can offer both speed and redundancy.
* Cloud Storage: Cloud platforms like Amazon S3 or Google Cloud Storage can be used for scalable storage. They support the storage of FITS files and their metadata.

### 1.2 Reading FITS Files: 
Can use the astropy.io.fits library in Python to read and manipulate FITS files. Provides core functionality for FITS file manipulation, coordinate transformations, time and date handling, and more.
```
from astropy.io import fits

# Open the FITS file
hdulist = fits.open('filename.fits')

# Get data from the primary HDU (Header Data Unit)
data = hdulist[0].data
header = hdulist[0].header
```

### 1.3 Data Cleaning:
* Validity Check: Use the astropy.io.fits module to open the FITS files. If a file doesn't open correctly, it might be corrupted.
* Data Completeness: Examine the headers of the FITS files to ensure that essential metadata is present. Flag or log any inconsistencies.
* Image Quality Filters: Check for images that might be unsuitable due to reasons like overexposure or underexposure. Histogram analysis of pixel values can help in this filtering.
* Outliers and Cosmic Rays: Use a median filter or specialized algorithms/tools like the L.A.Cosmic algorithm to remove cosmic rays.
* Handling Bad Pixels: Some pixels in CCD detectors might be defective. Create a bad pixel map and replace those pixels using interpolation or a median filter.

### 1.4 Image Calibration: 
* Dark Frame Subtraction: Dark frames are FITS images taken with the camera shutter closed. Obtain an average dark frame for the observation session or time period. Use astropy.io.fits to subtract this master dark frame from each observational FITS image to correct for electronic noise.
* Flat Field Division: Flat frames, again in FITS format, capture uneven field illumination or sensor imperfections. Create a normalized master flat frame by averaging multiple individual flat frames. Use astropy.io.fits to divide each dark-subtracted observational image by this master flat frame.

### 1.5 Reference Image Creation:
* Baseline Image Selection: Determine criteria for what makes an image "normal." This could be based on typical star configurations, absence of known anomalies, etc. Use visualization tools (DS9) to manually select and curate a set of reference images.
* Reference Database: Store these baseline images in a structured manner, either on disk or in cloud storage. Keep accompanying metadata accessible for future comparisons.
* Periodic Updates: As more FITS images are acquired and the universe's dynamic nature can introduce new "normal" scenarios, it's vital to periodically update this reference dataset.

### 1.6 Metadata Handling: 
FITS headers contain valuable metadata (e.g., exposure time, date, telescope coordinates). Extract this information and store it alongside processed images or in a database for future use.

### 1.7 Convert to a Common Format: 
If we intend to use computer vision tools or other image processing libraries like OpenCV, we might find it easier to convert FITS data to a common format like PNG or JPEG. However, this can result in a loss of precision.
```
import matplotlib.pyplot as plt

plt.imsave('output.png', data, cmap='gray')
```

## 2. Image Analysis:
In the realm of image analysis, various techniques exist. The proposed method below represents one approach, but as we progress, adjustments based on data insights may be necessary:
* Object Detection: Identifying and locating objects within our images
* Motion Detection: Observing changes between frames to detect movement
* Cosmic Ray Hits Detection: Pinpointing sharp streaks or bright spots indicative of cosmic rays
* Anomaly Verification: Cross-referencing detected objects against a known library to identify any outliers or unexpected findings

### 2.1 Object Detection:
Use traditional image processing combining image differencing with blob detection, subject to change (exploratory, many different techniques can be employed like template matching)
* Difference Computation: Use `cv2.absdiff` to compute the absolute difference between the reference and the new image.
* Thresholding: Use `cv2.threshold` to apply thresholding and get a binary image highlighting the changes.
* Blob Detection: Use `cv2.findContours` to detect blobs (connected components) in the binary image. This will give you the coordinates of detected objects.

### 2.2 Motion Detection: 
Check consecutive frames to determine the motion of objects. Objects moving at a faster rate may be closer to debris or satellites, while slower-moving objects may be asteroids or comets.
* Comparing consecutive frames among the processed images in the object detection step can allow us to detect motion. We can track the detected blobs across frames using OpenCV's `cv2.calcOpticalFlowPyrLK` or using feature matching methods.


### 2.3 Cosmic Ray Hits Detection: 
Cosmic rays may appear as sharp streaks or bright points in images. Implement a filter or pattern recognition to identify these.
* Use a combination of morphological operations (cv2.erode, cv2.dilate) and edge detection (cv2.Canny) to accentuate and detect these features.

### 2.4 Anomaly Verification: 
For detected objects, compare them against a library of known objects. Objects not fitting any known profile are marked as potential anomalies.
* Using our reference library of known objects, use OpenCV's template matching `cv2.matchTemplate` to see if a detected object matches any object from the library.
* If the object's profile doesn't match any known template or falls below a certain similarity threshold, mark it as an anomaly.

## 3. Astrometry and Photometry:
Use tools like Astrometry.net or Source Extractor to extract astrometric and photometric data.
The identified objects' coordinates can be compared across frames to determine motion and compute astrometric data.
* Position and Velocity Determination: Calculate the position and velocity of detected anomalies.
* Compare with Known Database: Use astrometric data to compare anomalies with known objects in databases like the Minor Planet Center.
* Mock Astrometry for Testing: Create mock astrometric data to validate the identification process.

## 4. Post-Processing:
* Filtering Results: Filter out false positives, potentially using a trained machine learning model or by setting thresholds on detection confidence.
* Data Formatting: Convert data into desired formats. For astrometric measurements, ensure data aligns with standards such as those accepted by the Minor Planet Center. (Store in metadata)

## 5. Notification and Output:
* Email Notification: Set up a notification system (like SMTP with Python) to email researchers when moving objects are detected.
* Data Storage: Save all detected objects, cosmic ray hits, and other value-added data into a database or structured file system.
* Web Interface (optional): Develop a simple web interface where researchers can query and view detected events and images.

## 6. Automation:
* Scheduling: Automate the entire pipeline to run periodically (e.g., every 24 hours). Tools like cron (for Linux) can be used.

## Documentation and Code:
* Version Control: Use Git for version control.
* Documentation: Document the entire process, tools used, methods, and results. Tools like Sphinx can be used for Python documentation.
* Hosting: Host the entire project on platforms like GitHub or GitLab.

## Continuous Improvement and Feedback:
* Testing: Regularly test the system with new data.
* Feedback Loop: Establish a feedback mechanism where astronomers and experts can flag errors, helping to improve the model/system over time.