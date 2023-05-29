Table: RawImage
* id: id - primary key
* path: string - unique
* annotation_id: string - unique ("source_unique_id in the class Annotation")
* georgraphical_region: enum ("Geographical Source in the path of Annotation")
* text_in_image: boolean (TII in Annotation)
* text_on_watermark: boolean (TOW in Annotation)
* incomplete: boolean (IW in Annotation)
* multiple_bounding_boxes: boolean (MII in Annotation)
* no_bounding_boxes: boolean (NII in Annotation)
* lines_in_bounding_boxes: boolean (SLBB in Annotation)
* ruler_in_bounding_boxes: boolean (RBB in Annotation)
* other_markings_in_bounding_boxes: boolean (OABB in Annotation)

Table: BoundingBox
* id: id - primary key
* raw_image_id: id - foreign key to RawImage
* x: float
* y: float
* width: float
* height: float
* rotation: float
* label: enum

Table: Image
* id: id - primary key
* bounding_box_id: id - foreign key to BoundingBox - unique
* path: string - unique

Table: Contour/Prediction/Encoding? (not sure about the name here)
* id: id - primary key
* image_id: id - foreign key to Image
* path: string - unique
* model_version: string (model we used to generate this)

We need:
1. A short script to create the 3 tables
2. db_utils.py file that has:
    1. function insert_annotations_to_db(annotations: Annotation), which takes as a parameter the annotions already parsed via parse_raw_annotations (i.e. the Annotation class).
    2. function query_images(label: Optional[Label], flags: List[Flag]), which queries all images with either a label set or some flags or both.
    3. insert_encoding?_to_db(image_id: int, path: str, model_version: str) - insert a new prediction into the db


 