# Quality Assurance Report – Vehicle Detection Practice 02

## 1. Project Summary

This report records the results of my self-review of the CVAT vehicle detection practice project.

| Metric | Result |
|---|---:|
| Images in exported dataset | 5 |
| Categories | 1 |
| Category name | vehicle |
| Exported annotations | 5 |
| Expected boxes | 5 |
| Export format | COCO 1.0 |
| CVAT task ID | 2830881 |

## 2. Export Verification

I inspected the downloaded COCO ZIP archive and verified that it contains:

`annotations/instances_default.json`

I read the JSON data and confirmed:

- 5 image records
- 1 category
- 5 annotation records
- Category ID 1: `vehicle`

The original image files are stored separately in the project's `images/` directory.

## 3. Self-Review Checklist

The following checks were used during the manual review:

- [x] Each of the five images has a car annotation.
- [x] One bounding box was created for each car.
- [x] The same `vehicle` label was used.
- [x] The COCO export completed successfully.
- [x] The exported JSON contains five image records.
- [x] The exported JSON contains five annotation records.
- [x] The exported JSON contains one category.

## 4. Quality Review Limitations

This was a self-directed exercise and the quality review was completed by the same person who created the annotations.

No independent annotator reviewed the boxes. No inter-annotator agreement, model evaluation, or production acceptance test was conducted.

The counts and category information were verified from the exported JSON. Visual box accuracy was checked manually in CVAT.

## 5. Conclusion

The export contains the expected five image records, five annotation records, and one object category.

The project demonstrates basic object detection annotation and COCO export using CVAT.

This is a small practice dataset and should not be presented as a production-ready dataset.
