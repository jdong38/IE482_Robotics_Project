# IE482_Robotics_Project
IE 482 Robotics Industrial Engineering Project

# Vision Based Sorting System Using Size and Shape Detection
# Initial Project Proposal

Team Member:

* Jason Dong, {jdong38@buffalo.edu}

---

## Project Objective

The goal of this project is to design and build a small scale automated warehouse sorting system that classifies objects based on their size and/or shape and sorts them into separate bins. The system will use a camera and computer vision software to detect objects as they move through a sorting area. Based on measured features such as width, height, area, aspect ratio, or approximate shape, the system will send a command to a robotic sorting mechanism that redirects the object into the correct location.

This project is intended to model a simplified version of an industrial material handling system used in warehouses, distribution centers, and manufacturing facilities. For example, a warehouse may need to sort incoming or outgoing packages into different lanes based on package size, shipping category, or whether an item fits within a certain dimensional limit. This project will demonstrate a small scale version of that process by using vision based sensing and robotic actuation to automatically identify and sort objects in real time.

## Contributions

This project is unique because it applies robotics and computer vision to an Industrial Engineering problem: automated material handling and warehouse sorting. The system focuses on object geometry, such as size, area, and shape, which are important in warehouse operations where packages may need to be routed based on their physical dimensions.

The project also combines multiple robotics concepts into one working system, including camera based sensing, image processing, decision logic, microcontroller communication, and physical actuation. The final system could be expanded in the future to include additional classification features, such as weight sensing, barcode scanning, conveyor speed control, or machine learning based object recognition.

## Project Plan

The system will be developed using Python and OpenCV for object detection and classification. A camera will be positioned above or in front of a sorting area to capture objects as they pass through a fixed region of interest. The program will process each camera frame, isolate the object from the background, and calculate features such as contour area, bounding box width, bounding box height, aspect ratio, and approximate shape.

The main classification goal will be to sort objects by size, such as small versus large packages. If time allows, the system will also incorporate shape-based logic, such as distinguishing between square and rectangular objects or identifying objects that exceed a certain width to height ratio. This approach keeps the project achievable while still allowing for additional complexity if the basic system is completed early.

After the object is classified, the Python program will send a sorting command to an Arduino microcontroller through USB serial communication. The Arduino will control a servo motor or small gate mechanism that physically redirects the object into one of two or more bins. Example classifications may include small packages versus large packages, square objects versus rectangular objects, or acceptable objects versus oversized objects.

The hardware setup will include a camera or webcam, laptop, Arduino Uno, servo motor, sorting arm or gate, and test objects made from cardboard, foam, or small boxes. If available, a simple conveyor belt may be used to move objects through the detection zone. If a conveyor belt is not available, the system can still be demonstrated by manually sliding objects through the camera’s detection area.

Resources used for this project will include OpenCV documentation for contour detection and shape analysis, Arduino documentation for servo motor control, and online tutorials related to Python Arduino serial communication. The project will be tested by running multiple objects through the system and measuring whether each object is classified and sorted correctly.

## Milestones/Schedule Checklist

* [x] Complete this proposal document. *Due June 8*
* [ ] Define object categories for sorting, such as small/large or square/rectangle. *Due June 14*
* [ ] Gather hardware materials, including camera, Arduino, servo motor, test objects, and sorting bins. *Due June 21*
* [ ] Develop basic OpenCV object detection using contours and a fixed region of interest. *Due June 28*
* [ ] Create size based classification logic using object area, width, and height. *Due July 5*
* [ ] Build the physical sorting mechanism using a servo-controlled arm or gate. *Due July 12*
* [ ] Integrate the Python vision system with the Arduino servo control. *Due July 19*
* [ ] Add shape-based classification logic if the size based system is working reliably. *Due July 26*
* [ ] Test sorting accuracy using multiple object trials. *Due August 2*
* [ ] Improve reliability by adjusting camera position, lighting, thresholds, and timing. *Due August 5*
* [ ] Create progress report. *Due date TBD*
* [ ] Record demonstration videos and collect final performance results. *Due August 7*
* [ ] Create final presentation. *Due August 10*
* [ ] Finalize code comments, setup instructions, and troubleshooting notes. *Due August 12*
* [ ] Provide system documentation, including README.md. *Due August 14*

## Measures of Success

* [ ] The camera successfully detects objects within the sorting area.
* [ ] The system correctly calculates object features such as area, width, height, and aspect ratio.
* [ ] The program correctly classifies objects into at least two categories based on size.
* [ ] The system includes basic shape-based classification if time allows.
* [ ] The Arduino receives sorting commands from the Python program.
* [ ] The servo-controlled sorting mechanism physically redirects objects into the correct bin.
* [ ] The system achieves at least 80% sorting accuracy over a set of repeated test trials.
* [ ] The final demonstration clearly shows real-time sensing, decision-making, and actuation.
* [ ] Another student can follow the README instructions to run the system independently.
