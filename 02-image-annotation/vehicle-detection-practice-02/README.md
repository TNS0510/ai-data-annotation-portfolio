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
- **Job status:** Completed

## Folder Structure

```text
vehicle-detection-practice-02/
├── README.md
├── annotation-guidelines.md
├── qa-report.md
├── data/
│   └── cvat-coco-export.zip
└── screenshots/
    ├── 01-project-overview.png
    ├── 02-task-overview.png
    ├── 03-task-preview.png
    ├── 04-vehicle-annotation.png
    ├── 05-completed-annotation-job.png
    └── 06-coco-export-success.png
```

## Screenshots and Evidence

The following screenshots document the annotation workflow and successful completion of the exercise.

1. [CVAT Project Overview](screenshots/01-project-overview.png)
2. [Task Overview](screenshots/02-task-overview.png)
3. [Task Preview – Five Frames](screenshots/03-task-preview.png)
4. [Vehicle Bounding-Box Annotation](screenshots/04-vehicle-annotation.png)
5. [Completed Annotation Job](screenshots/05-completed-annotation-job.png)
6. [Successful COCO Export](screenshots/06-coco-export-success.png)

## Annotation Workflow

1. Created a project in CVAT.
2. Defined the object label `vehicle`.
3. Created a task and uploaded five images.
4. Opened the annotation job.
5. Drew one bounding box around the car in each image.
6. Reviewed the annotations.
7. Saved and completed the annotation job.
8. Exported the annotations in COCO 1.0 format.
9. Inspected the exported JSON and verified the image, category, and annotation counts.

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

The COCO ZIP contains the annotation JSON. The original image files are retained separately and are not included in this public GitHub repository.

The images were sourced from Pixabay. Their licence conditions should be observed when using or redistributing the original files.

## Project Status

Completed as a self-directed learning and portfolio exercise.