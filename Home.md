## Introduction:

Libstaroffice is a new project for converting [StarOffice v1-v5](https://en.wikipedia.org/wiki/StarOffice) files ; it is based on [librevenge](https://sourceforge.net/p/libwpd/wiki/librevenge/) (see [Document Liberation Project](http://www.documentliberation.org/projects/)).

**Note:**
* actually it is only at the early stages, it may be used to convert simple spreadsheet' files (i.e. files which do not contain any macros, any embedded charts, pictures, ...). For other files, it is better to use [http://oooconv.free.fr/oooconv/oooconv_en.html](http://oooconv.free.fr/oooconv/oooconv_en.html).

## Developers:
  see [https://github.com/fosnola/libstaroffice/wiki/Developers](https://github.com/fosnola/libstaroffice/wiki/Developers)

## Recognized Formats:

1. **.sda** v3-v5 files: basic, only try to retrieve some shapes and some graphic's formatting.
2. **.sdc** v3-v5 files: try only to retrieve the sheets' main content:

* the cells' text, value and formula with their formatting,
* the column widths and the row heights,
* the sheets' names,
* the cells' comments,
* the header/footer contents.
