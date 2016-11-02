Requirement:

    No. of Positive Image = 200

    No. of Negative Image = 339;

    (For better Result No. of Positive Image > 1000, Positive:negative = 1:2 proportion.)

Folder Structure

    Testingxml -> positive_images

                    -> negative_images

                    -> positives.txt

                    -> negatives.txt

    bin -> data

         -> opencv_traincascade.exe

         -> opencv_createsamples.exe

Step 1: Create folder named positive_images and moved all postitive images to this folder.

Step 2: Create folder named negative_images and moved all negative images to this folder.

Step 3: Open cmd box where posistive and negative folder exist.  Create the positives.txt file (descriptor file for the positives_images folder) by using this cmd line by using the following command.

        find ./positive_images -iname "*.jpg" > positives.txt

        sed -i 's/.jpg/.jpg 1 0 0 50 50/' positives.txt

        parameters:   1 means no. of detect object

                            0 means start position x

                            0 means start position y

                            50 means width for detect object

                            50 means height for detect object

                            (x, y, width, height)which is the location of detect object in an image.

Step 4: Create the negatives.txt file (descriptor file for the negative_images folder) by using this cmd line.

        find "E:/testingxml/negative_images" -iname "*.jpg" > negatives.txt

Step 5: Open cmd box where opencv_createsamples.exe exist. Create training dataset from 200 positive images by using the following command line.

        opencv_createsamples -info "E:\testingxml\positives.txt" -vec "E:\testingxml\vecfile.vec" -num 200 -w 50 -h 50

Step 6: Training dataset can view by using following command line.

        opencv_createsamples -vec "E:\testingxml\vecfile.vec" -show 

Step 7: Make data folder

        mkdir data

Step 8: Train the model using following command line.

        opencv_traincascade -data data/ -vec "E\testingxml\vecfile.vec" -bg "E\testingxml\negatives.txt" -numPos 20 -numNeg 339 -numStages 10 -nsplits 2 -w 50 -h 50 -minhitrate 0.999 -maxfalsealarm 0.5

Step 9: The resulting model file can be found in the data folder and is named cascade.xml.

-num : number of images

-w : width

-h : height

-numPos : number of positive images

-numNeg : number of negative images

-numStages : number of Stages to be trained

-nsplits : minimun number of nodes in tree

-minhitrate :   Minimal desired hit rate for each stage of the classifier. 

                    Overall hit rate may be estimated as (min_hit_rate ^ number_of_stages) 

                    For example :

                        You have 1000 positive samples. 

                        You want your system to detect 900 of them. 

                        So desired hitrate = 900/1000 = 0.9. 

                        Commonly, put minhitrate = 0.999

-maxfalsealarm :    Maximal desired false alarm rate for each stage of the classifier. 

                            Overall false alarm rate may be estimated as (max_false_alarm_rate ^ number_of_stages)

                            For example :

                                You have 1000 negative samples.

                                Because it’s negative, you don’t want your system to detect them. 

                                But your system (it has error), will detect some of them.

                                Let error be about 490 samples, so false alarm = 490/1000 = 0.49. 

                                Commonly,put false alarm  = 0.5

More Information

1. http://www.computer-vision-software.com/blog/2009/06/opencv-haartraining-detect-objects-using-haar-like-features/comment-page-1/

2. http://docs.opencv.org/2.4/doc/user_guide/ug_traincascade.html

3. http://www.computer-vision-software.com/blog/2009/11/faq-opencv-haartraining/