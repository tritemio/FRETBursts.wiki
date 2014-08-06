This documents describes the "Draft 0.2" of the [HDF5-smFRET file format](http://fretbursts.readthedocs.org/en/latest/HDF5_format.html).

> **NOTE:** This is currently a work-in-progress. 
>Comments and suggestions are encouraged from all the interested parties.

##Data fields

- **`/timestamps_t`**: (array int or float) contains **all** the recorded timestamps
- **`/detectors_t`**: (array of integers) contains the detector number for each timestamp in `/timestamps_t`. Each physical detector (for example donor and acceptor channels) needs to have a 
unique label (a positive integer including zero). For example, measurements of smFRET and polarization anisotropy with a single donor-acceptor pair have 4 detectors, and it needs 4 different labels.
- **`/timestamps_unit`**: (float) time in seconds of one unit increment in timestamps. Normally, `/timestamps_t` contains integers and the unit increment is be determined by the acquisition electronics. However, `/timestamps_t` can also contain floats and express the time in seconds. In this case `/timestamps_unit` will set to 1.
