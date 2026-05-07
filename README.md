# SGFA

## Baseline GitHub Link

| Baseline | GitHub Link |
|:--- |:---|
| TDA | https://github.com/kdiAAA/TDA |

## Datasets

TDA expects all datasets to be placed under one root directory, e.g. `$DATA`, and the runner accepts that root through `--data-root` (default: `./dataset/`).

```text
$DATA/
|-- imagenet/
|-- caltech-101/
|-- oxford_pets/
|-- stanford_cars/
|-- ...
```

### Benchmarks

| Benchmark | Runner datasets |
|:---|:---|
| Out-of-Distribution | `I/A/V/R/S` |
| Cross-Domain | `caltech101/dtd/eurosat/fgvc/food101/oxford_flowers/oxford_pets/stanford_cars/sun397/ucf101` |

### Dataset Layout

| Dataset | Runner key | Expected directory under `$DATA` | Required contents |
|:---|:---|:---|:---|
| ImageNet | `I` | `imagenet/` | `images/val/` with ImageNet validation folders; `classnames.txt` is also prepared for reuse by ImageNet variants. |
| ImageNet-A | `A` | `imagenet-adversarial/` | `imagenet-a/`; copy `classnames.txt` from `imagenet/`. |
| ImageNetV2 | `V` | `imagenetv2/` | `imagenetv2-matched-frequency-format-val/`; copy `classnames.txt` from `imagenet/`. |
| ImageNet-R | `R` | `imagenet-rendition/` | `imagenet-r/`; copy `classnames.txt` from `imagenet/`. |
| ImageNet-Sketch | `S` | `imagenet-sketch/` | `images/`; copy `classnames.txt` from `imagenet/`. |
| Caltech101 | `caltech101` | `caltech-101/` | `101_ObjectCategories/`; `split_zhou_Caltech101.json`. |
| OxfordPets | `oxford_pets` | `oxford_pets/` | `images/`; `annotations/`; `split_zhou_OxfordPets.json`. |
| StanfordCars | `stanford_cars` | `stanford_cars/` | `cars_test/`; `cars_test_annos_withlabels.mat`; `devkit/`; `split_zhou_StanfordCars.json`. |
| Flowers102 | `oxford_flowers` | `oxford_flowers/` | `jpg/`; `imagelabels.mat`; `cat_to_name.json`; `split_zhou_OxfordFlowers.json`. |
| Food101 | `food101` | `food-101/` | `images/`; `meta/`; `license_agreement.txt`; `README.txt`; `split_zhou_Food101.json`. |
| FGVCAircraft | `fgvc` | `fgvc_aircraft/` | `images/`; dataset text files including `variants.txt` and `images_variant_test.txt`. |
| SUN397 | `sun397` | `sun397/` | `SUN397/`; partition text files; `split_zhou_SUN397.json`. |
| DTD | `dtd` | `dtd/` | `images/`; `imdb/`; `labels/`; `split_zhou_DescribableTextures.json`. |
| EuroSAT | `eurosat` | `eurosat/` | `2750/`; `split_zhou_EuroSAT.json`. |
| UCF101 | `ucf101` | `ucf101/` | `UCF-101-midframes/`; `split_zhou_UCF101.json`. |

### Class Name Sources

| Dataset group | Class name source |
|:---|:---|
| ImageNet | Hard-coded ImageNet class list in TDA. |
| ImageNet-A / ImageNetV2 / ImageNet-R / ImageNet-Sketch | `classnames.txt`, using ImageNet folder ids as keys. |
| FGVCAircraft | `variants.txt`, with test samples from `images_variant_test.txt`. |
| Other cross-domain datasets | The fixed `split_zhou_*.json` test split files. |

## Prompts

TDA builds CLIP text weights by replacing underscores in each class name with spaces, formatting every template with the class name, encoding the prompts with CLIP, normalizing each text embedding, averaging the embeddings for each class, and normalizing the averaged class embedding again.

### Seven-Template Ensemble

Used by `ImageNet`, `ImageNet-A`, `ImageNetV2`, `Caltech101`, `StanfordCars`, and `SUN397`.

```text
itap of a {}.
a bad photo of the {}.
a origami {}.
a photo of the large {}.
a {} in a video game.
art of the {}.
a photo of the small {}.
```

### Single-Template Datasets

| Dataset | Prompt template |
|:---|:---|
| DTD | `{} texture.` |
| EuroSAT | `a centered satellite photo of {}.` |
| FGVCAircraft | `a photo of a {}, a type of aircraft.` |
| Food101 | `a photo of {}, a type of food.` |
| Flowers102 | `a photo of a {}, a type of flower.` |
| OxfordPets | `a photo of a {}, a type of pet.` |
| UCF101 | `a photo of a person doing {}.` |

### ImageNet-R and ImageNet-Sketch Prompt Ensemble

Both `ImageNet-R` and `ImageNet-Sketch` use the same 80-template ensemble.

```text
a bad photo of a {}.
a photo of many {}.
a sculpture of a {}.
a photo of the hard to see {}.
a low resolution photo of the {}.
a rendering of a {}.
graffiti of a {}.
a bad photo of the {}.
a cropped photo of the {}.
a tattoo of a {}.
the embroidered {}.
a photo of a hard to see {}.
a bright photo of a {}.
a photo of a clean {}.
a photo of a dirty {}.
a dark photo of the {}.
a drawing of a {}.
a photo of my {}.
the plastic {}.
a photo of the cool {}.
a close-up photo of a {}.
a black and white photo of the {}.
a painting of the {}.
a painting of a {}.
a pixelated photo of the {}.
a sculpture of the {}.
a bright photo of the {}.
a cropped photo of a {}.
a plastic {}.
a photo of the dirty {}.
a jpeg corrupted photo of a {}.
a blurry photo of the {}.
a photo of the {}.
a good photo of the {}.
a rendering of the {}.
a {} in a video game.
a photo of one {}.
a doodle of a {}.
a close-up photo of the {}.
a photo of a {}.
the origami {}.
the {} in a video game.
a sketch of a {}.
a doodle of the {}.
a origami {}.
a low resolution photo of a {}.
the toy {}.
a rendition of the {}.
a photo of the clean {}.
a photo of a large {}.
a rendition of a {}.
a photo of a nice {}.
a photo of a weird {}.
a blurry photo of a {}.
a cartoon {}.
art of a {}.
a sketch of the {}.
a embroidered {}.
a pixelated photo of a {}.
itap of the {}.
a jpeg corrupted photo of the {}.
a good photo of a {}.
a plushie {}.
a photo of the nice {}.
a photo of the small {}.
a photo of the weird {}.
the cartoon {}.
art of the {}.
a drawing of the {}.
a photo of the large {}.
a black and white photo of a {}.
the plushie {}.
a dark photo of a {}.
itap of a {}.
graffiti of the {}.
a toy {}.
itap of my {}.
a photo of a cool {}.
a photo of a small {}.
a tattoo of the {}.
```
