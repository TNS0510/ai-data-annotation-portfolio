# Vehicle Detection – Practice 02

## Project Overview

This is my second AI data annotation portfolio project. I used CVAT to practise image annotation for object detection by drawing bounding boxes around cars in five images.

The goal was to learn how to identify objects, create accurate bounding boxes, apply consistent labels, and export annotations in COCO format.

## Project Details

- **Project type:** Image annotation / Object detection
- **Annotation tool:** CVAT
- **Dataset:** 5 vehicle images
- **Object category:** vehicle
- **Total bounding boxes:** 5
- **Export format:** COCO 1.0
- **Annotation date:** December 11, 2026
- **Task ID:** 2830881

## Folder Structure

```text
vehicle-detection-practice-02/
├── README.md
├── annotation-guidelines.md
├── qa-report.md
├── data/
│   └── cvat-coco-export.zip
└── images/
    ├── jaclou-dl-car-8607713_1920.jpg
    ├── pexels-auto-2179220_1920.jpg
    ├── piro4d-car-1880381_1920.jpg
    ├── piro4d-car-1890494_1920.jpg
    └── piro4d-maserati-gran-turismo-1649119_1920.jpg
```

## Annotation Workflow

1. Created a project in CVAT.
2. Defined the object label `vehicle`.
3. Created a task and uploaded five images.
4. Opened the annotation job.
5. Drew one bounding box around the car in each image.
6. Reviewed the annotations.
7. Exported the annotations in COCO 1.0 format.
8. Inspected the exported JSON and verified the image, category, and annotation counts.

## Tools and Skills Practised

- CVAT
- Image annotation
- Object detection labelling
- Bounding-box annotation
- Dataset organisation
- COCO annotation export
- Basic annotation quality assurance

## Dataset and Experience Notes

This is a self-directed learning exercise using five images. The dataset contains one object category and is not a production-scale dataset.

I completed the annotations myself. The quality review was a self-check; no independent second annotator or inter-annotator agreement assessment was performed.

The COCO ZIP contains the annotation JSON. The original image files are stored separately in the `images/` directory.

Image source and licence details should be retained or verified before redistribution.

## Project Status

Completed as a learning and portfolio exercise.
